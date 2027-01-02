# Desempenho

## Resultado de referência (v1.4)

Medição de 23/12/2026, protocolo v1.4, janela de 120 s a partir do início dos ataques, cache de shaders quente.
Máquina: **AMD Ryzen 9 5950X + AMD Radeon RX 9070 XT**, Windows.

| Cenário | Quadros por segundo (média) | 1% low | p99 | Quadros ≥ 50 ms por rodada |
|---|---|---|---|---|
| Horda de Gaia (save congelado) | **39,53** | 17,0 | 38,4 ms | 16,8 |
| Início de Gaia | **39,89** | 24,8 | 36,0 ms | 4,1 |

- **1% low:** média dos quadros mais lentos (o 1% pior), em quadros por segundo.
- **p99:** 99% dos quadros ficam abaixo desse tempo.
- **Quadros ≥ 50 ms:** engasgos perceptíveis.

Esses números valem para essa máquina e essas cenas. Outros PCs podem ter resultados bem diferentes.

No uso normal, fora do protocolo, o desempenho oscila com a cena; relatos de jogo ficam entre ~39 e ~45 q/s, sem medição
formal.

## Benchmark v1.5 (desde 29/12/2026)

A partir de 29/12/2026, as comparações usam uma janela de medição mais curta, que começa num sinal objetivo do início do
combate: **60 s na horda e 30 s no início de Gaia**. É uma série nova: os números **não se comparam** com os de 120 s da
tabela acima.

| Cenário | Base da comparação (q/s) | EDGE em 4 SPUs | IC 97,5% |
|---|---|---|---|
| Horda de Gaia (60 s) | 37,86 | **+1,33%** | +0,11% a +2,55% |
| Início de Gaia (30 s) | 36,77 | **+2,00%** | +1,15% a +2,84% |

A/B de 60 pares por cenário, em 29–30/12/2026, com 0 falhas em 242 rodadas. A EDGE em 4 SPUs foi integrada e está ligada
por padrão desde 30/12. Nessa janela, a versão atual fica em torno de 37,5 a 38,5 q/s nos dois cenários.

## O jogo montado pelo launcher 🧪

O jogo montado pelo GOW3 Launcher, no PC do jogador, ainda não chega ao desempenho da versão de desenvolvimento. Numa
comparação preliminar de 6 pares por cenário (02/01/2027, benchmark v1.5), o pacote de teste ficou cerca de **5,8% abaixo
na horda e 7,1% abaixo em Gaia**. É um indício, não a medição oficial de 60 pares.

O código do jogo traduzido, a libsre e o compilador são os mesmos nos dois. Uma triagem mede separadamente cada uma das
oito diferenças encontradas entre eles (perfis de otimização, ajustes de funções, núcleos nativos da EDGE, dados do
executor, módulos de trabalho gerados na montagem, biblioteca gráfica e versão do runtime). Nenhuma causa foi atribuída
ainda. Parte dessas diferenças depende de dados gerados a partir do jogo, que não podem ir no pacote; nesses casos, a
saída é o launcher gerá-los no PC do próprio jogador.

## Como é medido

- Dois cenários fixos, sempre analisados separadamente: a **horda** de Gaia (a partir de um save congelado) e o **início
  de Gaia**.
- Rodadas alternadas entre a versão de referência e a candidata (ordem ABBA), com o cache de shaders quente.
- Decisões por intervalo de confiança, com critérios registrados antes de medir. Detalhes em
  [testes e método](TESTES_E_METODO.md).

## Histórico

| Data | Fase | Valor | Observação |
|---|---|---|---|
| 11/11/2026 | contador corrigido | ~10 q/s | antes disso o contador contava cada quadro duas vezes |
| 25/11 | fase do Poseidon | ~19,2 | EDGE em até 3 SPUs |
| 04/12 | fase do Poseidon | ~31 | marco de 30 q/s |
| 08/12 | fase do Poseidon | ~35,7 | fim da fase antiga |
| 10/12 | v1.4, Gaia | 38,06 / 38,27 | início do protocolo atual |
| 17/12 | v1.4, Gaia | 39,18 / 39,22 | executor nativo da wid 4 |
| 23/12 | v1.4, Gaia | 39,53 / 39,89 | envio à GPU a cada 250 desenhos |
| 30/12 | v1.5, Gaia | +1,33% / +2,00% | EDGE em 4 SPUs (janela nova, outra série) |

Números de fases diferentes não se comparam diretamente (cena, contador e protocolo mudaram).

## Em andamento 🧪

- **Triagem do desempenho do launcher**, descrita acima.
- **Próximo alvo de desempenho:** o código traduzido dos trabalhos da EDGE, que ainda guarda muitos valores na pilha.

## Onde o tempo vai (diagnóstico de 22–24/12)

Em combate, o quadro é fechado pelas cadeias de trabalho das SPUs (EDGE e wid 4). Na thread da EDGE, o tempo se divide
em código traduzido (~41–42%), núcleos nativos (~11–12%), runtime (~22–23%), cópias (~7–8%) e espera (~15–19%). O código
traduzido é "plano": nenhuma função isolada passa de ~4%. Por isso os ganhos recentes são pequenos e exigem medições
cuidadosas.

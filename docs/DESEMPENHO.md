# Desempenho

## Resultado atual (referência)

Medição de 23/12/2026, protocolo v1.4, janela de 120 s a partir do início dos ataques, cache de shaders quente.
Máquina: **AMD Ryzen 9 5950X + AMD Radeon RX 9070 XT**, Windows.

| Cenário | Quadros por segundo (média) | 1% low | p99 | Quadros ≥ 50 ms por rodada |
|---|---|---|---|---|
| Horda de Gaia (save congelado) | **39,53** | 17,0 | 38,4 ms | 16,8 |
| Início de Gaia | **39,89** | 24,8 | 36,0 ms | 4,1 |

- **1% low:** média dos quadros mais lentos (o 1% pior), em quadros por segundo.
- **p99:** 99% dos quadros ficam abaixo desse tempo.
- **Quadros ≥ 50 ms:** engasgos perceptíveis.

Esses números valem para essa máquina e essas cenas. Outros PCs podem ter resultados bem diferentes. Uma instalação feita
só a partir das fontes, sem os dados locais do PC de desenvolvimento, deu cerca de 19 q/s em 02/12/2026, numa cena
diferente; essa diferença está sendo investigada para o beta público ❔.

No uso normal, fora do protocolo, o desempenho oscila com a cena; relatos de jogo ficam entre ~39 e ~45 q/s, sem medição
formal.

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

Números de fases diferentes não se comparam diretamente (cena, contador e protocolo mudaram).

## Em andamento 🧪

- **Benchmark v1.5:** janela de medição mais curta (a partir de um sinal objetivo de início do combate), em validação. Se
  adotada, será uma série nova, não comparável à v1.4.
- **EDGE em 4 SPUs:** protótipo funcional; ganho de velocidade ainda não medido.

## Onde o tempo vai (diagnóstico de 22–24/12)

Em combate, o quadro é fechado pelas cadeias de trabalho das SPUs (EDGE e wid 4). Na thread da EDGE, o tempo se divide
em código traduzido (~41–42%), núcleos nativos (~11–12%), runtime (~22–23%), cópias (~7–8%) e espera (~15–19%). O código
traduzido é "plano": nenhuma função isolada passa de ~4%. Por isso os ganhos recentes são pequenos e exigem medições
cuidadosas.

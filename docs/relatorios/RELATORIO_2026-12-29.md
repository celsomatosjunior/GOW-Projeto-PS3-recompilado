# Relatório consolidado: 24 a 29/12/2026

> Documento datado. Versão pública: sem dados do jogo, endereços, logs ou caminhos locais. O estado atual está em
> [ESTADO_ATUAL.md](../estado/ESTADO_ATUAL.md); o método, em [MEDICOES.md](../medicao/MEDICOES.md).

> **Errata (29/12/2026, à tarde).** Este relatório chamou de "trava nova da GPU" uma falha vista em 26/12 com o C3 ligado. Ela
> não era nova: seis eventos de GPU sem resposta coincidiram com execuções do projeto desde 01/12, um deles numa rodada de
> referência. A origem ainda não foi determinada: pode envolver código, driver, hardware ou interação entre eles. Isso não
> demonstra que o C3 é inocente nem que as taxas são iguais. O C3 e a EDGE em 4 SPUs continuam suspensos para integração. A
> parada de SPUs no menu também foi vista depois sem a EDGE em 4 SPUs. Dados no
> [relatório consolidado](RELATORIO_CONSOLIDADO_2026-12-29.md). O texto abaixo fica como foi publicado.

## 1. Resumo

- **Nenhum ganho de velocidade foi integrado neste período.** A referência continua em ~39,5–39,9 quadros reais por
  segundo nos dois benchmarks de Gaia, no computador de desenvolvimento (A/B de 23/12/2026).
- As três tentativas no lock de linha (C2, C3a, C3) terminaram sem aprovação e estão desligadas. O C3 está
  **suspenso** por uma trava nova da GPU (ver a errata no topo).
- Uma pesquisa externa propôs quatro frentes. A conferência local não encontrou, em nenhuma, tempo evitável que
  justifique uma implementação agora.
- A frente em estudo é estrutural: a EDGE em 4 SPUs. O protótipo funciona, mas está **suspenso para integração** e
  ainda não foi medido.

## 2. Lock de linha: C2, C3a e C3

A/B oficiais de 60 pares por cenário, entre execuções. Intervalos de confiança de 95% da diferença de q/s.

| Candidato | O que muda | Horda | Início de Gaia | Decisão |
|---|---|---|---|---|
| C2 | importa a memória de vídeo na inicialização da ponte | fluidez favorável | −1,3% a +1,0% | inconclusivo, desligado |
| C3a | o re-run do SPURS que não grava solta o lock sem aviso | −0,2% a +1,9% | −0,8% a +0,8% | inconclusivo, desligado |
| C3 | o lock global vira faixas por linha | −0,6% a +1,1% | +0,1% a +2,0% | não aprovado, **suspenso** |

**C3 em detalhe (26/12; 60 pares válidos na horda e 59 em Gaia).**

| Métrica | Horda | Início de Gaia |
|---|---|---|
| 1% low | −3,3% a +0,8% (cruza a margem) | +0,5% a +3,0% |
| p99 | −1,0% a +0,8% | −1,7% a −0,5% |
| Quadros ≥ 50 ms | −7,1% a +6,0% (cruza a margem) | −26,4% a −4,8% |

Pelo critério registrado antes da série, não foi aprovado. Pela regra revisada depois (seção 4), o benefício também
não ficaria demonstrado: o IC 97,5% de q/s em Gaia vai de −0,04% a +2,18%.

**A trava nova da GPU** (ver a errata no topo). Numa rodada do lado do candidato (Gaia, par 13), a leitura de uma superfície esperou 2 s por
uma cópia da GPU que nunca foi sinalizada (`vk::wait_for_event has timed out`). Os jobs da EDGE ficaram presos
esperando o RSX e o jogo ficou 20 s sem quadros. A assinatura não é a das quedas do Vulkan de 24/11 nem a da espera do
label 0x51.

- Exposição: 1 ocorrência em 120 rodadas do candidato; 0 em 119 da base.
- IC 95% exato da taxa do candidato: de 1 em 22 a 1 em 4.700 rodadas. Da base: até 1 em 32. **Isso não separa os dois
  lados e não é uma taxa de falha estabelecida.**
- Hipóteses, nenhuma demonstrada: a GPU ou o driver não concluiu um comando enviado; ou, com as faixas, a cópia ficou
  atrás de trabalho que dependia do processador sob uma faixa.

O C3 fica desligado e só volta com hipótese causal nova.

## 3. Pesquisa externa e conferência local

A pesquisa leu projetos públicos de recompilação e emulação: o ps3recomp e o seu fork usado em *Demon's Souls*,
XenonRecomp, ReXGlue, PS2Recomp, N64Recomp, Project ReLink, HeyListen e o RPCS3, entre outros. A cobertura foi por componentes, não de
repositórios inteiros. Nenhum código foi incorporado. De projetos GPL-3.0, só princípios podem ser aproveitados, com
implementação própria.

A conferência local comparou cada proposta com o código e com medidas do jogo. Os contadores são sondas locais, fora do
build e fora de qualquer A/B.

| Proposta | Origem da ideia | O que foi conferido | Situação |
|---|---|---|---|
| Caminho enxuto do DMA das SPUs | fork do ps3recomp de JonathanDC64 (MIT) | leitura do código e perfil de 24/12: teto de 0,2–0,4 ms por quadro. Sem contador próprio | encerrada para desempenho |
| Acordar só a SPU que recebeu trabalho | ps3recomp, PR 819 (MIT) | 70–72% dos despertares são inúteis, o que atinge o critério registrado; mas o atraso evitável é de ~0,05 ms por quadro em cada thread da EDGE | adiada por baixo retorno |
| Corte do envio à GPU no fim do passe | Project ReLink (GPL-3.0, só o princípio) | a GPU fica ocupada ~3,5–3,7 ms por quadro; não foi demonstrado que antecipar o primeiro envio encurte o quadro | encerrada |
| Marcar de uma vez as páginas confirmadas por `VirtualQuery` | fork de JonathanDC64 (MIT) | ~4–5 chamadas por segundo no DMA e ~72 na verificação de módulos, durante o combate: custo desprezível | encerrada para desempenho |

Ressalvas:
- A baixa ocupação da GPU não exclui dependências entre CPU e GPU. A leitura do quadro pelo MLAA continua sendo uma.
- Na última linha, a gravação não atômica do mapa de páginas é uma questão de correção à parte, sem frente aberta.
- Os contadores valem para o combate de Gaia e da horda.

## 4. Método de medida

- **Critério revisado em 26/12**, para séries novas: benefício com IC 97,5% de q/s acima de zero em pelo menos um
  cenário e não inferioridade de −1% nos dois. Detalhes em [MEDICOES.md](../medicao/MEDICOES.md), seção 11.
- **A/B dentro da mesma execução: não adotado (27/12).** Contra um efeito conhecido (a EDGE traduzida, mais lenta), o
  A/B entre execuções detectou a diferença nos dois cenários (−3,3% a −0,3% na horda; −3,9% a −1,1% em Gaia). O método
  novo não excluiu zero em nenhum e mostrou viés de posição na horda.
- **Janela mais curta, em validação.** O A/A de 30 pares foi favorável à janela de 30 s, mas a adoção depende da série
  de sensibilidade em andamento. Até lá, vale a janela de 120 s.

## 5. Frente em estudo: a EDGE em 4 SPUs

O corpo do quadro é ocupado pelas listas da EDGE em 3 SPUs. O protótipo cria um anel de saída próprio para a quarta,
sob uma chave desligada por padrão. Ele não está neste repositório.

- Reprodução fora do jogo: 512 de 512 jobs com o mesmo resultado quando só o número da SPU muda. Isso não prova o
  comportamento concorrente.
- No jogo: 30 de 30 inicializações, morte e reinício, e a quarta SPU executando listas da EDGE.
- **Duas anomalias abertas, as duas com a chave ligada**, em 80 rodadas (40 com a chave e 40 sem): um processo que terminou sozinho
  em combate e uma rodada com SPUs paradas no menu, antes de o protótipo agir. Não reapareceram em 40 rodadas
  dirigidas, o que não as explica e ainda é compatível com uma taxa de até ~7% por rodada.
- **Situação:** suspenso para integração. Está autorizada só a medição, nos dois cenários. Não há resultado de desempenho.

## 6. O que continua aberto

- A causa da trava nova da GPU (ver a errata no topo) e das duas anomalias da EDGE em 4 SPUs.
- A travada rara na abertura com o label 0x51 parado em 0.
- 45 e 60 quadros reais por segundo; a progressão pela campanha; o desempenho da instalação limpa.

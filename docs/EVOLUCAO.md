# Evolução do projeto

Datas de 2026, salvo indicação. Velocidades em quadros reais por segundo (q/s). **Atenção à comparação:** até 11/11 o contador contava
cada quadro duas vezes (um "~19" daquela época eram ~10 reais); de 17/11 a 08/12 as medidas são da fase do Poseidon; a
partir de 10/12 usam o protocolo v1.4 nos cenários de Gaia. Números de fases diferentes não se comparam diretamente.

| Período | O que aconteceu | Velocidade registrada |
|---|---|---|
| 15–26/10 | Primeiro: um launcher em C++ sobre o RPCS3. Auditoria do ps3recomp, analisador do executável, pesquisa de outros projetos de recompilação | — |
| 28–29/10 | **Primeira execução nativa no PC.** Primeira imagem, menu, Novo Jogo e fase do Poseidon | ~3 a ~9 (contador antigo) |
| 03–09/11 | 24 módulos de trabalho das SPUs traduzidos; primeiros núcleos nativos da biblioteca gráfica EDGE | ~12 a ~18 (contador antigo) |
| 10–16/11 | Contador corrigido; integração do renderizador RSX do RPCS3 por meio de uma ponte adaptada do trabalho de Arnaldo Lima; executor das listas da EDGE | ~10 (reais) |
| 17–23/11 | Correção do desync da fila de comandos da GPU e de um impasse entre a GPU e as SPUs; saves funcionando | ~13 a ~15,7 |
| 24–30/11 | Listas da EDGE em até 3 SPUs | ~19,2 a ~19,7 |
| 01–07/12 | Antisserrilhado (MLAA) liberado, instruções AVX2/FMA no PPU, um módulo SPU que rodava interpretado passa a ser traduzido, segunda instância do agendador SPURS, otimização guiada por perfil (PGO) | ~22 → **~31 (04/12)** → ~35,5 |
| 08–14/12 | Novo *skinning* da EDGE; protocolo de medição v1.4 | ~35,7 (fim da fase antiga); v1.4: 38,06 e 38,27 |
| 15–21/12 | Executor nativo do gerenciador de trabalhos da wid 4 (E4) integrado | 39,18 e 39,22 |
| 22–28/12 | Envio de comandos à GPU a cada 250 desenhos integrado; correção de uma travada rara na abertura (label 0x51, subfamília 1→2); vários experimentos não aprovados; pesquisa em outros projetos; marco pré-beta pessoal | **39,53 e 39,89 (23/12)** |
| 29–31/12 | Revisão da estabilidade (GPU sem resposta) e relatório consolidado; janela de medição mais curta validada (benchmark v1.5); **EDGE em 4 SPUs integrada**; encerramento limpo ao fechar a janela; beta pessoal portátil congelado em 30/12 | v1.5: base de 37,86 (horda) e 36,77 (Gaia); EDGE em 4 SPUs: +1,33% e +2,00% |
| 01/01/2027 | Análise de viabilidade do beta público (parecer: viável com condições); primeira versão do GOW3 Launcher, que monta o jogo no PC do jogador; laço 52A4 nativo e teto de 120 quadros não aprovados | — |
| 01–02/01/2027 | Pacotes de teste do launcher: o 0.1 foi reprovado, o 0.2 parava em combate, o 0.3 corrigiu a causa (caminho com acento) e o 0.4 completou créditos e licenças. Nenhum foi publicado | jogo montado pelo launcher: ~6% a 7% abaixo da referência (comparação preliminar, em investigação) |

## Maiores ganhos

Cada valor foi medido sobre a versão do dia, na fase indicada; não se somam.

| Data | Mudança | Ganho registrado |
|---|---|---|
| 25/11 | Listas da EDGE em até 3 SPUs | +4,2 q/s |
| 02/12 | Cópias do antisserrilhado liberadas | +3,7 q/s |
| 03/12 | AVX2/FMA no PPU | +2,9 q/s |
| 04/12 | Módulo SPU antes interpretado agora traduzido | +2,2 a +3,1 q/s |
| 06/12 | Segunda instância do SPURS com 2 SPUs | +2,0 q/s |
| 08/12 | Novo *skinning* da EDGE | +1,5 q/s |
| 17/12 | Executor nativo da wid 4 (E4) | horda +0,53 q/s (significativo); Gaia +0,65 (inconclusivo) |
| 23/12 | Envio à GPU a cada 250 desenhos | horda +0,90; Gaia +1,30 q/s (significativo), menos engasgos |
| 30/12 | EDGE em 4 SPUs | horda +1,33%; Gaia +2,00% (significativo nos dois, benchmark v1.5) |

Tentativas que não ajudaram estão em [tentativas descartadas](TENTATIVAS_DESCARTADAS.md).

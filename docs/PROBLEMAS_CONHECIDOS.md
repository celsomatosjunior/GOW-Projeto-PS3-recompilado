# Problemas conhecidos

Situação em 02/01/2027. ✅ corrigido · ⚠️ aberto · 🧪 em teste · ❔ não testado.

## Estabilidade

| Problema | O que acontece | Situação |
|---|---|---|
| GPU sem resposta | a imagem para, a janela fica sem imagem e o Windows registra que a placa deixou de responder; o jogo precisa ser fechado | ⚠️ aberto. Sete ocorrências desde 01/12/2026, a última em 01/01/2027; seis delas em ~257 horas de execução medidas até 29/12 (cerca de 2 a cada 100 horas, com incerteza grande). Aconteceu em duas versões de driver e também na versão de referência. A origem (código, driver, placa ou combinação) não foi determinada |
| Travada rara na abertura (label 0x51, subfamília 0→1) | o jogo para por volta de 13 s após abrir | ⚠️ aberto; causa desconhecida |
| Travada rara na abertura (label 0x51, subfamília 1→2) | idem | ✅ corrigido em 23/12/2026 |
| Parada em combate com o jogo numa pasta com acento | o jogo parava de desenhar quadros em combate quando ficava numa pasta com acento no nome (o cache de shaders ia para outro lugar e a gravação falhava sem parar) | ✅ corrigido no launcher 0.3-teste (02/01/2027) e conferido num PC, em pasta com acento: montagem, jogo, saves e 30 inicializações. Falta conferir em outro PC. Versões anteriores à correção devem ficar em pasta sem acento |
| Falha ao fechar a janela | o Windows registrava um erro ao encerrar, porque partes do jogo ainda rodavam enquanto a memória era liberada | ✅ corrigido em 30/12/2026: fechar a janela espera a gravação em curso e termina sem erro |
| Save incompleto em gravação longa | se uma gravação passar de 10 s e o jogo for fechado, o save pode sair incompleto (visto só num teste que segura a gravação de propósito) | ⚠️ limitação conhecida; salve e espere antes de fechar |
| Paradas das SPUs no menu | vistas com o menu rodando muito acelerado e a janela minimizada; ocorreram com e sem a EDGE em 4 SPUs | ⚠️ em investigação |
| Duas ocorrências raras de 28/12/2026 com a EDGE em 4 SPUs | um processo que terminou sozinho em combate e uma parada de SPUs no menu | ⚠️ sem causa demonstrada; não reapareceram nas 177 rodadas de combate seguintes |
| Desync da fila da GPU | a imagem travava | ✅ corrigido em 18/11/2026 |
| Impasse entre GPU e SPUs | o jogo travava girando | ✅ corrigido em 19/11/2026 |

## Funcionalidade

| Item | Situação |
|---|---|
| Diálogo de escolha de save do sistema | ⚠️ não é desenhado; vale o foco inicial do jogo (o autosave) |
| Menu sem limite de quadros | ⚠️ o menu roda a milhares de quadros por segundo; um limite fora do combate está planejado |
| Vídeos no launcher | ⚠️ o FFmpeg não vem no pacote de teste; sem ele, os vídeos ficam com a tela preta (o X pula). A forma de resolver para o beta está em definição |
| Sombra de borda reta no chão | ⚠️ aberto; falta comparar com o RPCS3 |
| Campanha depois da Tumba de Ares | ❔ não testada de forma completa |
| Áudio | ❔ sem teste próprio |
| Outros PCs | ❔ não testados formalmente; o launcher só foi testado num PC |
| Controles de PS4, PS5 e Xbox | 🧪 leitura que segue o último controle usado, feita para o beta pessoal; ainda não testada com controles físicos pelo launcher |
| Outras versões (regiões) do jogo | ❔ o primeiro beta fica limitado à edição BCES00510 01.00; a montagem completa a partir de outras edições não foi validada |

## Desempenho

- 🧪 O jogo montado pelo launcher ficou cerca de 6% a 7% abaixo da versão de desenvolvimento numa comparação preliminar
  (02/01/2027). As diferenças entre os dois estão sendo medidas uma a uma — veja [desempenho](DESEMPENHO.md).

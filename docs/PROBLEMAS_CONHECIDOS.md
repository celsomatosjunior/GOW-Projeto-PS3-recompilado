# Problemas conhecidos

Situação em 31/12/2026. ✅ corrigido · ⚠️ aberto · ❔ não testado.

## Estabilidade

| Problema | O que acontece | Situação |
|---|---|---|
| GPU sem resposta | a imagem para, a janela fica sem imagem e o Windows registra que a placa deixou de responder; o jogo precisa ser fechado | ⚠️ aberto. Seis ocorrências desde 01/12/2026 em ~257 horas de execução, em duas versões de driver, inclusive na versão de referência. A origem (código, driver, placa ou combinação) não foi determinada |
| Travada rara na abertura (label 0x51, subfamília 0→1) | o jogo para por volta de 13 s após abrir | ⚠️ aberto; causa desconhecida |
| Travada rara na abertura (label 0x51, subfamília 1→2) | idem | ✅ corrigido em 23/12/2026 |
| Falha ao fechar a janela | o Windows registra um erro ao encerrar, porque partes do jogo ainda rodam enquanto a memória é liberada | ⚠️ correção em validação; até lá, não foi observada corrupção de saves |
| Save incompleto em gravação longa | se uma gravação passar de 10 s e o jogo for fechado, o save pode sair incompleto (visto só num teste que segura a gravação de propósito) | ⚠️ aberto; salve e espere antes de fechar |
| Paradas das SPUs no menu | vistas com o menu rodando muito acelerado e a janela minimizada | ⚠️ em investigação |
| Desync da fila da GPU | a imagem travava | ✅ corrigido em 18/11/2026 |
| Impasse entre GPU e SPUs | o jogo travava girando | ✅ corrigido em 19/11/2026 |

## Funcionalidade

| Item | Situação |
|---|---|
| Diálogo de escolha de save do sistema | ⚠️ não é desenhado; vale o foco inicial do jogo (o autosave) |
| Menu sem limite de quadros | ⚠️ o menu roda a milhares de quadros por segundo; um limite fora do combate está planejado |
| Campanha depois da Tumba de Ares | ❔ não testada de forma completa |
| Áudio | ❔ sem teste próprio |
| Outros PCs | ❔ não testados formalmente |
| Controles de PS4, PS5 e Xbox por USB e Bluetooth | ❔ em preparação para o beta; hoje a leitura padrão é XInput |
| Outras versões (regiões) do jogo | ❔ relatadas como funcionando em teste do Celso; a montagem completa a partir de cada versão ainda não foi validada |

## Desempenho

- ⚠️ Uma instalação feita só a partir das fontes ficou bem mais lenta (~19 q/s em 02/12/2026) do que o PC de
  desenvolvimento (~40 q/s); investigação em andamento para o beta público.

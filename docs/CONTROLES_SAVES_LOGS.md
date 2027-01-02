# Controles, saves e logs

## Controles

| Item | Situação |
|---|---|
| Controle XInput (padrão Xbox) | ✅ leitura padrão hoje |
| PS4, PS5 e Xbox por USB e Bluetooth, com vibração e reconexão | 🧪 leitura que segue o último controle usado, feita no beta pessoal (30/12/2026) a partir de um fork MIT do ps3recomp (créditos mantidos); ainda não testada com controles físicos pelo launcher |
| Botões por posição (X do PlayStation = A do Xbox) | 📋 planejado |
| Teclado como reserva | 📋 planejado |
| Mapa de botões configurável | não previsto no primeiro beta |

"Detectado" não é o mesmo que "testado": cada modelo e conexão será marcado separadamente.

## Saves

- ✅ Criar, carregar e autosave por checkpoint funcionam (conferidos em 18/11/2026).
- ✅ Save manual no ponto de save, como no console.
- ✅ Lista de saves na ordem certa e nomes com data real (corrigidos em 18/11/2026).
- ⚠️ O diálogo de escolha de save do sistema não é desenhado; vale o foco inicial do jogo (o autosave).
- ⚠️ Se uma gravação passar de 10 s e o jogo for fechado, o save pode sair incompleto. Espere a gravação terminar antes de
  fechar.
- ✅ No launcher, os saves ficam numa pasta própria (`%LOCALAPPDATA%\GOW3Launcher\gamedata`), que atualizar o launcher não
  apaga. Para apagá-los, é preciso apagar essa pasta.

## Fechar o jogo

- ✅ Desde 30/12/2026, fechar a janela espera a gravação em curso (até 10 s) e termina sem erro. Conferido no menu, no
  carregamento, em combate e perto do save.
- ⚠️ Uma gravação que passe de 10 s ainda pode sair incompleta se o jogo for fechado; salve e espere antes de fechar.

## Logs

- Cada execução gera um log com o andamento e os erros.
- 🧪 No launcher: uma pasta única de logs (`%LOCALAPPDATA%\GOW3Launcher\logs`) e o botão "Preparar relatório", que junta
  processador, placa de vídeo, driver, Windows e versão, sem dados pessoais e sem arquivos do jogo. Caminhos com o nome de
  usuário do Windows são trocados por nomes neutros. O jogador lê o texto antes de enviar.

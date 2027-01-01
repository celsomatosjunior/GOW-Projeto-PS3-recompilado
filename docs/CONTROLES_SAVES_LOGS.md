# Controles, saves e logs

## Controles

| Item | Situação |
|---|---|
| Controle XInput (padrão Xbox) | ✅ leitura padrão hoje |
| PS4, PS5 e Xbox por USB e Bluetooth, com vibração e reconexão | 📋 em preparação para o beta, a partir de um fork MIT do ps3recomp (créditos mantidos) |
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
- 📋 No beta, os saves ficarão numa pasta própria, que atualizar ou desinstalar não apaga.

## Fechar o jogo

- ⚠️ Fechar a janela hoje pode registrar um erro no Windows durante o encerramento; a correção está em validação.
- 📋 O launcher pedirá o fechamento normal e esperará, sem forçar o encerramento do jogo.

## Logs

- Cada execução gera um log com o andamento e os erros.
- 📋 No beta: uma pasta única de logs, com botão para abri-la quando algo falhar. O log registrará processador, placa de
  vídeo, driver, Windows e versão do beta, sem dados pessoais e sem arquivos do jogo. Caminhos com o nome de usuário do
  Windows serão trocados por nomes neutros.

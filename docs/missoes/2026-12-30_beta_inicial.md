# Ordem para a IA local: beta inicial (30/12/2026, revisão 5)

MISSÃO: montar o primeiro beta local do GOW3 nativo, com um launcher pequeno e simples. Nesta missão, execute **apenas a Etapa A**.

## Regra de continuidade: não pare, siga

Ordem do Celso em 30/12: uma falha não interrompe o trabalho nem exige esperar resposta. Registre, use a alternativa segura abaixo, avise em uma linha e continue.

| Se acontecer | Faça e siga |
|---|---|
| A correção do encerramento não passar | Deixe-a fora da base, siga com o encerramento atual e continue corrigindo em separado. No beta, a tela avisa: "Salve no jogo antes de fechar". |
| A EDGE em 4 SPUs falhar | Reverta o commit dela, volte à configuração anterior validada e siga. |
| A base integrada falhar em algum teste | Descubra qual mudança causou, retire-a, recompile e repita os testes afetados. Se não achar a causa, use a última versão com todos os testes aprovados. |
| Dúvida sobre a versão base | Use a última com validação completa e registre qual foi e por quê. |
| Um item do beta travar (um controle, por exemplo) | Entregue sem ele, marcado como "não funciona" ou "não testado", e siga. |
| Desempenho pior ou inconclusivo | Investigue e amplie a medição. Se persistir, entregue o beta pessoal com o resultado real, sem chamar de aprovado. |
| Faltar controle físico, ou depender do Celso | Deixe para o roteiro dele e siga com o resto da fila. |

Seguir não é aprovar: teste que falhou continua registrado como falha, e nada reprovado entra na base.

Só estes casos esperam o Celso, e apenas a ação em si; o restante do trabalho continua: publicar, fazer push do `beta-1`, criar release ou repassar a pasta; apagar ou alterar saves dele, marcos congelados ou arquivos do jogo; qualquer outra ação que não possa ser desfeita.

## 0. Base

Use a versão aprovada, incluindo a EDGE em 4 SPUs e a correção do encerramento **somente se as respectivas validações e integrações já tiverem sido concluídas**. Autorização para integrar não equivale a validação concluída.

Ordem:
1. Termine a validação do encerramento em curso. Até lá, para o beta, só leia e planeje.
2. Aplique o commit da EDGE em 4 SPUs (já autorizado): ligada por padrão, com a chave para desligar.
3. Se a validação passar, aplique a correção do encerramento em outro commit. Se não passar, siga a regra de continuidade.
4. Compile e faça os testes já planejados: 12 fechamentos, 30 inicializações e 9 combates, um deles com a EDGE em 4 SPUs desligada. Se algo falhar, siga a regra de continuidade.
5. Antes de começar o beta, informe o nome da versão, os commits dos componentes (ps3recomp e GOWPS3) e o SHA-256 do executável base, e siga sem esperar resposta.

Preserve todos os marcos congelados, inclusive o pré-beta de 28/12. Congele também a base escolhida: executável, configuração e identificação do código. Trabalhe em checkout separado, no ramo `beta-1`, sem alterar a pasta nem os binários das medições. Respeite a reserva e não faça compilações ou testes simultâneos que possam contaminar as medições.

Não habilite experimentos adicionais (C2, C3a, C3, O2, pa1). Depois de congelada a base, novas melhorias ficam para a próxima versão. Launcher, controles e demais mudanças vão em commits separados, fáceis de reverter, sem acumular chaves permanentes.

## 1. Launcher (`GOW3Beta.exe`, em português)

Tela única, com quatro coisas:
- "Selecionar pasta do jogo" (lembra a escolha);
- estado: pronto, ou o que falta, em linguagem simples;
- controle detectado, pelo nome, atualizado ao ligar e desligar;
- "Jogar".

Sem resolução, gráficos, FPS ou opções avançadas. A imagem fica como na base. A chave da EDGE fica só documentada, para diagnóstico.

`GOW3Beta.exe` é só a interface de entrada. O executável nativo e as dependências podem ficar ao lado ou em subpasta própria. Não imponha arquivo único se isso complicar ou prejudicar a manutenção. Informe o tamanho do launcher e o tamanho total da instalação. Avalie reaproveitar o launcher de `app/` do ramo `main`, com a ressalva do item 2.

### 1.1. Pasta portátil (o Celso testa em outro PC)

- A pasta inteira é copiada para o outro PC e aberta pelo `GOW3Beta.exe`. Nada pode depender dos caminhos deste computador nem da pasta atual do processo.
- Antes de "Jogar", confira e avise em linguagem simples: AVX2 e FMA no processador (o código traduzido usa os dois), Visual C++, Vulkan, DLLs necessárias, permissão de escrita e espaço livre.
- **libsre:** o LEIA-ME deve mandar levar exatamente o `libsre_image.bin` usado neste build (com SHA-256), não uma libsre qualquer de outro firmware: a imagem precisa corresponder à que foi recompilada. Se ela falta ou difere, o launcher deve bloquear e explicar. O mesmo vale para o EBOOT.ELF: conferir contra o do build (a versão preparada que pula os vídeos), com SHA-256, e informar que o beta pula os vídeos.
- **Firmware:** sem variável definida, há um caminho fixo do PC de desenvolvimento. Aponte para uma pasta do próprio beta.
- **Privacidade:** troque nos logs os caminhos com o nome de usuário do Windows por nomes neutros.
- Antes de entregar, simule o outro PC: copie a pasta para outro caminho, sem as variáveis e sem os diretórios do projeto acessíveis, e confirme pelo log que nenhum caminho antigo foi usado.
- Leve um roteiro curto de testes, com espaço para anotar, e uma pasta única de logs. O log deve registrar processador, placa de vídeo, driver, Windows, versão do beta e, por controle, nome, USB ou Bluetooth e leitor usado. Sem dados pessoais nem arquivos do jogo.
- Esta pasta contém o `GOW3Native.exe`, gerado a partir da cópia do Celso: uso pessoal dele, não repassar. Diga isso no LEIA-ME.

## 2. Pasta do jogo

- Aceite a pasta que contém `PS3_GAME`. Edição suportada: BCES00510, versão 01.00.
- Confira os arquivos contra o manifesto de hashes já validado pelo projeto e registre a origem dele. **Não gere a referência a partir da própria pasta selecionada.**
- Não há manifesto validado dos arquivos do jogo (conferido em 30/12). Por isso, confira edição, versão e arquivos obrigatórios e mostre "integridade não conferida". EBOOT.ELF e `libsre_image.bin` são conferidos por SHA-256 e bloqueados se forem diferentes.
- Diferencie: pasta inválida, edição incompatível, arquivo ausente e hash divergente.
- A pasta selecionada é somente leitura. Arquivos gerados e temporários ficam na pasta de dados do beta (cache, HDD, saves e shaders apontados para ela pelas variáveis `PS3_HDD1_ROOT`, `PS3_HDD0_ROOT`, `PS3_GAMEDATA_ROOT` e a pasta dos shaders). Prove que nenhum arquivo da pasta do jogo foi criado ou alterado.
- Não inclua chaves, firmware nem decifrador.

## 3. Início do jogo

- Preserve os padrões de execução, imagem e desempenho da base (`PADROES_RODAR`).
- No uso normal, mantenha a EDGE em 4 SPUs ligada (se integrada). Para diagnóstico, permita uma substituição explícita e documentada, aplicada **depois** da limpeza do ambiente e registrada no log, sem opção na interface.
- Registre no log a configuração efetivamente aplicada e compare com a base. Qualquer diferença além das necessárias ao launcher, aos controles e ao isolamento de saves e logs é erro.
- Limpe as variáveis herdadas (PS3_*, SPU_*, SPURS_*, GCM_*, RSX_*, PAD_*, GOW3_*, VDEC_* e as demais de `PADROES_RODAR`) **só no ambiente do processo filho**. Confira também o `GOW3Native.env` ao lado do exe.
- Saves e logs em pasta própria do beta, que atualizar ou desinstalar nunca apaga.
- Se o jogo fechar com erro, mostre a mensagem e um botão para abrir a pasta de logs.

### 3.1. Fechar o jogo

O launcher nunca mata o processo do jogo: pede o fechamento normal e espera, mostrando "Fechando o jogo, aguarde". Fechar o launcher não pode encerrar o processo do jogo.

Limitação conhecida: se uma gravação passar de 10 s, o save pode sair incompleto (visto em 2 de 2, só na versão de teste que segura a gravação de propósito). **O beta continua sujeito a isso nessa condição.**

## 4. Controles

Referência: fork MIT https://github.com/JonathanDC64/ps3recomp, commit `892f8ddd6c3be82d2e1f6e520a9808b7426fb29d`, pasta `libs/input`.

- Adaptar apenas o necessário; **não substituir integralmente o nosso `cellPad.c`**.
- Resultado esperado: PS4, PS5 e Xbox, por USB e Bluetooth, com vibração e reconexão.
- Cada controle físico alimenta uma única entrada, mesmo visível por HID, SDL e XInput ao mesmo tempo. Considerar Steam Input e remapeadores.
- Troca para o último controle com entrada intencional; ao perder o foco ou desconectar, neutralizar estados e vibração.
- Botões por posição (X do PlayStation = A do Xbox). Mapa fixo. Teclado como reserva.
- Entradas automatizadas desligadas no uso normal, preservadas num caminho interno de testes.
- Diferenciar "detectado" de "testado".
- Manter créditos e o aviso MIT. Não copiar código dos projetos GPL-3.0 (Longshot, ReLink, HeyListen, Unleashed).

## 5. Testes (somente com saves isolados do beta)

- **Inicializações:** 30 pelo launcher.
- **Percurso funcional:** Novo Jogo, combate, salvar, fechar e carregar.
- **Fechamento:** fechar durante a gravação e conferir o save; fechar o launcher com o jogo aberto.
- **Quem testa:** a IA, no PC de desenvolvimento, faz inicializações, percurso, fechamento, pastas e desempenho; o Celso, no outro PC, testa controles e uso real.
- **Controles:** cada modelo por USB e Bluetooth; botões, analógicos, gatilhos, vibração, reconexão, perda de foco e dois controles.
- **Pasta do jogo:** as quatro situações do item 2, além de caminho com acento e espaço.
- **Desempenho:** contra a base congelada, mesmo estado de cache, critério registrado antes; equivalência exige que o IC caiba na margem.

## 6. Distribuição

- **Etapa A (agora):** beta pessoal em pasta portátil, para o Celso testar em outro PC dele.
- **Etapa B (futura, não executar):** depende de autorização específica. Pela regra do README, o pacote público não leva o `GOW3Native.exe` nem nada gerado a partir do jogo: a compilação acontece no PC do usuário, com a cópia dele.

## 7. Entrega

Caminho do beta, tamanhos, SHA-256, commits, dependências e resultados. Reavaliar cada problema conhecido como **reproduzido**, **não reproduzido** ou **não testado** (campanha após a Tumba de Ares; travada rara na abertura; GPU sem resposta; diálogo de escolha de save não desenhado; save incompleto acima de 10 s; anomalias da EDGE de 28/12). O ramo `beta-1` fica fora do envio de 05/01; nada de publicar, push do ramo ou release sem autorização.

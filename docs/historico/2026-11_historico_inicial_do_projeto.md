GOW3 PS3 PC / GOW3 PS3 NATIVE — HISTÓRICO COMPLETO DO PROJETO, PASSO A PASSO
==============================================================================
Autor e idealizador: Dr. Celso Matos Junior
Repositório: github.com/celsomatosjunior/GOWPS3 (privado)
Situação em 27/10/2026 (versão 0.6.0 do analisador)

Objetivo: jogar o God of War III (PS3, BCES00510) no PC com Windows. Isso tem dois caminhos:
  1. GOW3 PS3 PC: aplicativo para Windows especializado em rodar o jogo sobre o emulador RPCS3.
     Fica no ramo "main".
  2. GOW3 PS3 NATIVE: recompilação estática do código do PS3 (PowerPC/Cell) para código nativo
     x86-64 do PC, um "port nativo", sem emulador. Fica no ramo "native-recomp".


------------------------------------------------------------------------------
PRINCÍPIOS QUE O PROJETO SEGUE DESDE O INÍCIO
------------------------------------------------------------------------------
- Só a sua cópia do jogo. Nenhum arquivo do jogo (EBOOT, ELF, texturas, músicas, código gerado
  a partir dele), firmware ou chave vai para o GitHub.
- Nada de contornar DRM nem proteções. O EBOOT.BIN cifrado é convertido pelo RPCS3 que você
  já tem instalado. O analisador não contém chaves.
- Os relatórios (JSON/HTML) têm só metadados: endereços, contagens, nomes de bibliotecas.
- Sem resultados inventados. Compilar não é o mesmo que funcionar. "Idêntica" quer dizer
  "comparada e igual nos estados testados", e o relatório sempre mostra o que não foi provado.
- Os testes públicos (GitHub Actions) usam só programas sintéticos. A análise do jogo de verdade
  roda no seu computador.
- Componentes de terceiros só entram com licença compatível e crédito registrado.


==============================================================================
PARTE 1 — GOW3 PS3 PC (ramo main): o aplicativo sobre o RPCS3
==============================================================================
Passo 1. Auditoria técnica e protótipo do launcher GOW3 PS3 PC.
Passo 2. GOW3_PS3_PC.exe em C++/Win32 com o RPCS3 embutido, compilado automaticamente para
         Windows no GitHub Actions.
Passo 3. Instalação opcional do RPCS3 oficial pelo próprio aplicativo e verificação de
         compatibilidade do rpcs3.exe.
Passo 4. Diagnóstico de travamentos do RPCS3 no autoteste. Os relatórios do CI passaram a ser
         publicados no ramo "ci-logs".
Passo 5. Correções para o Windows:
         - o aplicativo cria a pasta de dados antes de abrir o RPCS3 (no Windows ele não cria);
         - o Visual C++ é instalado pelo instalador oficial da Microsoft, não por DLLs soltas,
           porque é o que o RPCS3 exige;
         - o vc_redist.x64.exe é localizado de forma robusta, e o RPCS3 compilado fica em cache.
Resultado: aplicativo funcional, que roda o jogo pelo RPCS3.


==============================================================================
PARTE 2 — GOW3 PS3 NATIVE (ramo native-recomp): rumo ao port nativo
==============================================================================

Passo 6. Auditoria do ps3recomp e primeiro teste diferencial
---------------------------------------------------------------
- ps3recomp (sp00nznet/ps3recomp, licença MIT): ferramenta que traduz código PowerPC do PS3 para
  C/C++. Ela é a base do port nativo.
- Criamos um "corpus" de funções de teste próprias, compiladas para PowerPC/Cell e executadas
  no QEMU (a referência).
- As mesmas funções são traduzidas pelo ps3recomp, compiladas para Windows x64 e comparadas.
- Resultado: 97 de 97 casos idênticos, no Linux e no Windows (clang-cl). Esse é o teste
  "ppu_diff", que roda a cada envio ao GitHub.

Passo 7. Fase 2: o GOW3_Native_Analyzer.exe (versão 0.1/0.2)
---------------------------------------------------------------
Programa para Windows que você roda no seu PC, sobre a sua cópia do jogo:
- identifica o arquivo: formato, se está cifrado, SHA-256, segmentos;
- analisa o código PPU: funções, importações (NIDs), syscalls, programas SPU embutidos, grafo
  de chamadas e funções candidatas à recompilação;
- recompila até 40 funções candidatas com o ps3recomp e as compila com o zig/clang incluído
  no pacote, gerando o GOW3_Native_RecompTest.exe;
- compara cada função recompilada com o código PowerPC original rodando numa CPU de
  referência (Unicorn, baseada no QEMU), a partir dos mesmos estados iniciais;
- grava relatorio_gow3.html, relatorio_gow3.json, funcoes_ppu.csv e analise.log.
Problemas resolvidos no caminho:
- Unicorn: modelo de CPU, flag CA do XER e conversões fcti* corrigidos na referência e
  documentados no relatório;
- empacotamento: zig 0.16, pilha de 64 MB para o Unicorn, Control Flow Guard desligado no
  .exe, leitura do código gerado em cp1252 no Windows;
- o arquivo C gerado para o jogo inteiro tinha 2,39 GB e o Clang recusou. Solução: recompilar
  só as funções escolhidas (passou para 5,9 MB).
- O teste de mutação (um erro proposital na tradução) prova que a comparação detecta erros.

Passo 8. Primeiro teste no God of War III (versão 0.2.1)
---------------------------------------------------------------
- Resultado: 11.060 funções PPU, 1.285.432 instruções, 184 importações de 13 bibliotecas e
  8 programas SPU embutidos.
- Das 40 funções testadas: 23 idênticas, 3 divergentes e 14 inconclusivas.
- As 3 divergências eram um erro real do ps3recomp (registrador CTR cortado em 32 bits),
  encontrado pelo nosso analisador e já corrigido na versão 0.16 do ps3recomp.

Passo 9. Atualização para o ps3recomp v0.16.0 (analisador 0.3.0)
---------------------------------------------------------------
- Versão do ps3recomp fixada no commit 749182e. Nosso patch ficou mínimo: só o "--toc" para
  arquivos ELF.
- Funções com instruções que o tradutor não reconhece são excluídas e contadas
  ("tradução incompleta").

Passo 10. Pesquisa do ecossistema (docs/PESQUISA_ECOSSISTEMA.md)
---------------------------------------------------------------
- Lidos os projetos e vídeos indicados: Bloodborne PC, The Last Guardian PC, ps3recomp,
  God of War: Ascension PC, Naruto, entre outros, mais uma varredura geral no GitHub e na web.
- Vídeo do port de inFAMOUS (PS4) e ferramenta REA também avaliados:
  - o PS4 usa x86-64 como o PC, o PS3 não, então o atalho do vídeo não serve para nós;
  - o REA não abre executáveis PowerPC de 64 bits (o tipo do PS3);
  - aproveitamos as ideias de pré-compilar shaders (para a fase gráfica) e de receber logs
    pelas Issues.

Passo 11. Versão 0.4.0: EBOOT.ELF automático e correções
---------------------------------------------------------------
- EBOOT.ELF gerado automaticamente: o analisador acha o seu RPCS3 e pede a ele a conversão
  ("rpcs3 --no-gui --decrypt") numa cópia do EBOOT.BIN. O original não é tocado.
- Versão conferida por SHA-256: EBOOT.BIN e EBOOT.ELF do BCES00510 01.00.
- Os 44 patches do God of War: Ascension para PC (arnaldolima1/gow-ascension-pc, licença MIT):
  - foram escritos para o ps3recomp 0.15 e mesclados à mão sobre o 0.16;
  - testes: 67 de 67 suítes do tradutor, 10 de 10 testes do runtime, sem regressão;
  - crédito registrado em LICENCAS.
- Corrigido o teste do ps3recomp no Windows que falhava.
- Proteção contra dados do jogo: a cada envio, o GitHub verifica que nenhum EBOOT, SELF, ELF
  do PS3, PSARC, PKG ou código gerado do jogo entrou no repositório.
- O CI baixa o RPCS3 oficial e testa a conversão de verdade com um arquivo sintético.

Passo 12. Versões 0.4.1 a 0.4.3: ajustes com o jogo de verdade
---------------------------------------------------------------
- 0.4.1: a única divergente (func_00396374) era a CPU de referência estourando o limite de
  5 milhões de instruções. Agora o caso é repetido com 400 milhões. Resultado: 16 de 16
  idênticos, e zero divergências no jogo.
- 0.4.2: o motivo de uma falha do RPCS3 passa a ser lido do log do próprio RPCS3.
- 0.4.3: dois erros do analisador ao abrir o RPCS3, ambos corrigidos:
  - o RPCS3 herdava a cópia do VCRUNTIME140.dll do pacote do analisador e parava com
    "Fatal Error". O seu Visual C++ nunca teve problema.
  - quando a conversão falhava, o RPCS3 ficava esperando alguém digitar uma KLIC no console.
    Agora o analisador acompanha e encerra.
- Teste no seu PC: o EBOOT.ELF foi gerado automaticamente a partir do EBOOT.BIN, idêntico
  byte a byte ao verificado.

Passo 13. Versão 0.5.0: memória de teste mais realista
---------------------------------------------------------------
- Os arquivos resultados_*.txt mostraram por que 14 funções eram inconclusivas: elas usam
  valores lidos da memória como índices e contadores, ou leem ponteiros globais que o jogo só
  preenche quando está rodando.
- Agora há 4 modos de memória: aleatória, só ponteiros e dois mistos (ponteiro, número pequeno
  ou float pequeno). A área de globais (.bss) também recebe valores, e tudo é idêntico nos dois
  lados.
- A divergência que já existia no ELF de teste grande foi explicada e continua sendo reportada:
  o ps3recomp trata a palavra 0x00000000 como "não faz nada", e o PowerPC real para nela.


Passo 14. Versão 0.6.0: estados reais do jogo e 64 casos por função
---------------------------------------------------------------
- 64 casos sintéticos por função (antes 16).
- Captura de estados reais pelo servidor GDB do RPCS3, que liga sozinho com o jogo em
  127.0.0.1:2345:
  - o analisador põe um breakpoint na entrada de cada função testada;
  - quando o jogo passa por ela, copia os registradores e as páginas de memória de 4 KB que a
    função usa. Para descobrir quais páginas, executa a função na CPU de referência com o jogo
    parado e busca pelo GDB cada página que ela tocar;
  - esses estados reais vão iguais para o código traduzido e para o PowerPC original, e o
    relatório mostra "Reais idênticos" por função.
- Requisito: o PPU Decoder do RPCS3 em "Interpreter (static)", só para o God of War III e só
  durante a captura. O analisador avisa se encontrar LLVM.
- Cuidados descobertos lendo o código do RPCS3:
  - ele não informa o XER e o FPSCR, então esses registradores entram zerados nos dois lados;
  - desconectar no meio da conversa derruba o RPCS3, por isso o analisador sempre termina
    retomando o jogo antes de sair;
  - depois da captura, o usuário deve fechar o jogo.
- Teste sem o jogo, no GitHub:
  - o corpus do projeto roda no QEMU, que fala o mesmo protocolo GDB, e 64 estados reais de
    16 funções são capturados;
  - no Windows, os 64 deram idênticos pelo código-fonte e pelo .exe;
  - o erro proposital também foi detectado nos estados reais.
- As capturas ficam só no computador do usuário. A proteção do repositório bloqueia esses
  arquivos.

------------------------------------------------------------------------------
EVOLUÇÃO DOS RESULTADOS NO GOD OF WAR III (40 funções testadas)
------------------------------------------------------------------------------
  Versão    Idênticas  Divergentes  Inconclusivas
  0.2.1        23          3            14     (3 = erro do CTR no ps3recomp antigo)
  0.4.0        25          1            14
  0.4.1        26          0            14
  0.5.0        28          0            12

Leitura honesta:
- Zero divergências: em tudo que pôde ser comparado, o código traduzido fez exatamente o que o
  PowerPC faz.
- Das 28 idênticas, 7 têm de 13 a 16 casos comparados e são a evidência mais sólida. As demais
  têm poucos casos: os outros falharam igual nos dois lados.
- Os estados são sintéticos. Isso prova a tradução dessas funções, não que o jogo rode.

Escada de progresso do port nativo:
  1. Ferramentas compiladas ................... concluído
  2. Executável analisado ..................... concluído (11.060 funções)
  3. Código PPU recompilado ................... parcial (40 funções isoladas testadas)
  4. Código SPU recompilado ................... a fazer
  5. Runtime inicializado ..................... a fazer
  6. Primeiro quadro renderizado .............. a fazer
  7. Menu principal ........................... a fazer
  8. Gameplay ................................. a fazer
  9. Salvamento e carregamento ................ a fazer
  10. Jogo completo ........................... a fazer


------------------------------------------------------------------------------
COMO USAR O ANALISADOR (versão atual)
------------------------------------------------------------------------------
1. Baixe o ZIP do GitHub Actions (link enviado na conversa) e extraia numa pasta.
2. Abra GOW3_Native_Analyzer.exe.
3. Clique em "Pasta…" e escolha a pasta do jogo (a que contém PS3_GAME).
4. Confira a linha RPCS3. O RPCS3 é detectado sozinho; se não for, use "Procurar…".
5. Clique em "Analisar". O relatório abre no navegador.
6. Para mandar o resultado, basta o relatorio_gow3.json. Não publique as pastas "trabalho" e
   "recomp_test", porque têm material derivado do jogo.


------------------------------------------------------------------------------
PRÓXIMOS PASSOS
------------------------------------------------------------------------------
A. Rodar a captura de estados reais no God of War III (versão 0.6.0) e analisar o relatório.
B. Com estados reais funcionando, passar a testar funções que chamam outras funções, saindo
   das funções isoladas. É a ponte para a etapa 3 da escada (todo o código PPU recompilado).
C. Depois: programas SPU (etapa 4) e o runtime mínimo que inicializa o jogo (etapa 5).

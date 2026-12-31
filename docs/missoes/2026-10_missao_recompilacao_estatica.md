# GOW3 PS3 NATIVE — PROJETO DE RECOMPILAÇÃO ESTÁTICA PARA WINDOWS

Você é o engenheiro responsável por transformar God of War III original de PlayStation 3 em um aplicativo Windows x64 independente, por meio de engenharia reversa, análise binária, recompilação estática e reimplementação dos serviços de sistema.

## OBJETIVO

Criar `GOW3_PS3_NATIVE.exe`, capaz de executar God of War III usando código de CPU recompilado antecipadamente para Windows, sem depender do executável, das bibliotecas ou da interface do RPCS3 em tempo de execução.

Não quero um launcher que esconda o RPCS3.

Não quero apenas renomear o emulador.

Quero estudar e implementar a abordagem de recompilação estática utilizada por projetos como ps3recomp.

A execução poderá utilizar um runtime próprio para serviços de PS3 e tradução gráfica RSX, mas não poderá depender de um processo RPCS3.

## REPOSITÓRIOS OBRIGATÓRIOS

Analise o código real dos seguintes projetos:

1. https://github.com/sp00nznet/ps3recomp
2. https://github.com/soyjxck/dod3-recomp
3. https://github.com/sp00nznet/scottpilgrim
4. https://github.com/deadinside28/bloodborne_pc
5. https://github.com/FelipePrado0/gow3_pc
6. https://github.com/RPCS3/rpcs3

Utilize RPCS3 como referência de comportamento e testes, não como dependência do aplicativo final.

Não copie componentes de outros projetos sem verificar a compatibilidade de suas licenças.

## FASE 1 — PRESERVAR O PROJETO FUNCIONAL

O projeto GOW3 PS3 PC atual já inicializa God of War III e chega ao gameplay usando RPCS3.

Não destrua nem substitua essa versão.

Crie uma nova branch chamada `native-recomp`.

Mantenha a versão existente como referência de execução, diagnóstico e comparação.

## FASE 2 — AUDITORIA REAL DO PS3RECOMP

Clone o repositório ps3recomp e examine:

- Ferramentas de análise de ELF.
- Detecção de funções PowerPC.
- PPU lifter.
- SPU lifter.
- Modelagem de memória.
- Tratamento de endianness.
- Serviços LV2.
- Sistema RSX.
- Backend Direct3D 12.
- Integração com Windows.

Identifique componentes completos, experimentais e ainda ausentes.

Compare com Drakengard 3 e Scott Pilgrim, verificando quais partes realmente executam código recompilado.

Não trate documentação ou testes sintéticos como prova de que God of War III funciona.

## FASE 3 — ANALISAR GOD OF WAR III

Trabalhe exclusivamente com arquivos do jogo fornecidos legitimamente pelo usuário.

Alvo inicial: God of War III PS3, serial BCES00510.

Identifique:

1. Estrutura do executável.
2. Seções ELF.
3. Funções PPU.
4. Programas SPU.
5. Dependências PRX.
6. Importações de serviços do sistema.
7. Chamadas de áudio.
8. Comandos RSX.
9. Estruturas de memória.
10. Funções de inicialização.

Crie relatórios automatizados.

Não inclua executáveis comerciais, chaves proprietárias ou recursos do jogo no repositório público.

Não implemente contorno de DRM. Utilize somente entradas preparadas licitamente.

## FASE 4 — RECOMPILAÇÃO PPU

Utilize ps3recomp para gerar código C/C++ equivalente às funções PPU.

Compile o código gerado para Windows x64 usando LLVM/Clang.

Implemente testes diferenciais contra o comportamento observado no RPCS3.

Valide registradores, memória, operações vetoriais, chamadas indiretas e fluxo de execução.

Não declare a fase concluída apenas porque o código compilou.

## FASE 5 — RECOMPILAÇÃO SPU

Identifique e extraia, por métodos lícitos, os programas SPU necessários.

Traduza as instruções para código executável no PC.

Implemente ou reutilize, respeitando licenças:

- Memória local SPU.
- DMA.
- Mailboxes.
- Sincronização.
- Operações SIMD.
- Comunicação PPU/SPU.
- Agendamento de tarefas.

Compare os resultados com a execução de referência.

## FASE 6 — RUNTIME WINDOWS

Crie uma camada própria para substituir os serviços de PS3 necessários ao jogo.

Priorize:

- Memória.
- Threads.
- Sincronização.
- Arquivos.
- Áudio.
- Controles.
- Temporização.
- Salvamentos.

O runtime deve utilizar APIs Windows ou bibliotecas abertas compatíveis.

Não exija instalação de firmware PS3 se as funções necessárias puderem ser implementadas legalmente no runtime próprio.

## FASE 7 — RENDERIZAÇÃO

Estude o backend RSX do ps3recomp.

Priorize Direct3D 12 se estiver mais funcional que Vulkan.

Implemente progressivamente:

- Processamento dos comandos RSX.
- Tradução de shaders.
- Texturas e buffers.
- Depth/stencil.
- Render targets.
- Sincronização CPU/GPU.
- Cache de shaders.
- Escalonamento de resolução.

A primeira meta é renderizar corretamente um quadro do jogo, não oferecer imediatamente 4K ou 240 FPS.

## FASE 8 — EXECUTÁVEL NATIVO

Produza `GOW3_PS3_NATIVE.exe`.

O aplicativo não deverá executar `rpcs3.exe`, carregar bibliotecas internas do RPCS3 ou solicitar uma instalação do emulador.

Ele poderá usar bibliotecas abertas de renderização, áudio e controles.

Mantenha arquivos comerciais do jogo separados do programa distribuído.

## FASE 9 — MELHORIAS

Somente após o jogo iniciar corretamente no novo runtime, implementar progressivamente:

- Resolução 1080p, 1440p e 4K.
- FSR e RCAS.
- Patches de FPS validados.
- Cache persistente.
- Overlay de desempenho.
- Configurações de controles.
- Otimizações para AMD Ryzen, Intel Core Ultra e GPUs externas.

Não priorize melhorias visuais antes de obter execução correta.

## FASE 10 — VALIDAÇÃO E ENTREGA

Configure GitHub Actions com Windows x64.

Para cada etapa, gere um artefato de teste com logs.

Classifique o progresso em:

1. Ferramentas compiladas.
2. Executável analisado.
3. Código PPU recompilado.
4. Código SPU recompilado.
5. Runtime inicializado.
6. Primeiro quadro renderizado.
7. Menu principal.
8. Gameplay.
9. Salvamento e carregamento.
10. Jogo completo.

Nunca confunda compilação com execução funcional.

Não invente resultados, benchmarks ou testes.

## PRIMEIRA TAREFA — EXECUTAR AGORA

Não comece reescrevendo todo o projeto.

1. Crie a branch `native-recomp`.
2. Preserve a versão RPCS3 funcional.
3. Clone e compile ps3recomp.
4. Estude os projetos Drakengard 3 e Scott Pilgrim.
5. Configure a estrutura inicial de recompilação do God of War III.
6. Crie um pipeline para analisar um ELF do jogo fornecido pelo usuário.
7. Gere um relatório das funções PPU, programas SPU e importações identificadas.
8. Faça um teste de recompilação de um conjunto pequeno de funções PPU.
9. Compile esse conjunto para Windows x64.
10. Publique o relatório, os testes e o primeiro artefato no GitHub.

Se os arquivos do jogo não estiverem disponíveis no ambiente de desenvolvimento, solicite os dados mínimos necessários ou crie ferramentas locais para análise, sem inventar resultados.

**Não me entregue outro launcher RPCS3. Quero a primeira evidência verificável de recompilação estática de código PS3 para Windows.**

Continue trabalhando por etapas, preservando o que já funciona e informando claramente os bloqueios técnicos.
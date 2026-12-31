# GOW3 PS3 NATIVE — FASE 2: ANÁLISE E RECOMPILAÇÃO DO JOGO REAL

A execução 38795795676 foi concluída com sucesso, demonstrando 97/97 comparações corretas e 1.533 instruções PowerPC traduzidas e executadas no Windows.

Agora quero avançar da prova de conceito para o código real do God of War III de PS3 (BCES00510).

**OBJETIVO PRINCIPAL**

Analisar o executável original do jogo e produzir a primeira recompilação verificável de funções reais do God of War III para Windows x64, sem depender do RPCS3 durante a execução do código recompilado.

## 1. Preservação do projeto

- Manter intacta a versão funcional baseada em RPCS3.
- Trabalhar exclusivamente na branch `native-recomp`.
- Preservar os testes já aprovados.
- Não alterar componentes que estejam funcionando sem necessidade.

## 2. Preparar a análise do jogo

O executável original encontra-se normalmente em:

`PS3_GAME/USRDIR/EBOOT.BIN`

Desenvolva uma ferramenta Windows que permita selecionar o EBOOT.BIN ou um ELF previamente preparado de forma legítima.

A ferramenta deverá:

- Identificar o formato do arquivo.
- Detectar se está criptografado.
- Identificar arquitetura e seções executáveis quando possível.
- Gerar hashes SHA-256 para identificação.
- Informar se o arquivo está pronto para análise.
- Gerar um relatório técnico.

Se o EBOOT.BIN estiver criptografado, não tente contornar proteções. Informe claramente que é necessário um ELF legitimamente preparado pelo usuário.

**Não envie arquivos comerciais, código proprietário ou executáveis do jogo ao GitHub.**

## 3. Criar um analisador local

Desenvolva `GOW3_Native_Analyzer.exe`, um programa Windows que execute localmente a análise do arquivo selecionado.

Ele deverá identificar, quando disponíveis:

1. Funções PPU.
2. Endereços e tamanhos.
3. Seções de código.
4. Importações e chamadas de sistema.
5. Dependências PRX.
6. Referências a programas SPU.
7. Fluxos de execução.
8. Funções candidatas à recompilação estática.

O programa deve produzir relatórios JSON e HTML, sem incluir bytes ou instruções proprietárias desnecessárias.

## 4. Primeira recompilação real

Depois da análise, selecionar um conjunto pequeno de funções reais do jogo que sejam adequadas para um teste inicial.

Utilizar ps3recomp para traduzir essas funções PowerPC para C/C++ e compilar para Windows x64 usando LLVM/Clang.

Gerar um executável de teste separado do RPCS3.

O teste deverá:

- Executar as funções recompiladas.
- Validar registradores e memória.
- Comparar resultados com uma implementação de referência.
- Detectar divergências.
- Produzir logs reproduzíveis.

Se não houver um método válido de fornecer entradas e estados equivalentes, não inventar uma comparação. Documentar a limitação.

## 5. Construir a infraestrutura do runtime

Iniciar a arquitetura do runtime independente:

- Gerenciamento de memória PPU.
- Endianness PowerPC.
- Chamadas indiretas.
- Tratamento de exceções.
- Threads e sincronização.
- Interface para futuros módulos SPU.
- Abstração de serviços LV2.

Priorizar componentes mínimos necessários aos testes.

Não implementar um emulador completo disfarçado de recompilador.

## 6. Compilação no GitHub Actions

Criar um workflow Windows x64 que:

- Compile as ferramentas de análise.
- Compile o runtime inicial.
- Execute os testes de recompilação.
- Publique relatórios.
- Gere os executáveis Windows.

O workflow público deverá funcionar sem os arquivos proprietários do jogo, utilizando testes sintéticos.

A análise real do God of War III deve ocorrer localmente, no computador do usuário, ou em ambiente privado devidamente autorizado.

## 7. Entregáveis obrigatórios

Quero receber:

1. `GOW3_Native_Analyzer.exe` funcional.
2. Um ZIP Windows x64 com as dependências necessárias.
3. Um relatório das funções do jogo identificadas, após análise local.
4. Código recompilado de funções reais, após fornecimento do executável adequado.
5. Um programa de teste que execute essas funções no Windows.
6. Resultados de validação reproduzíveis.
7. Atualização da escala de progresso das 10 etapas.

Não declare a recompilação do God of War III concluída apenas porque os testes sintéticos passaram.

## 8. EXECUÇÃO IMEDIATA

Comece agora criando o analisador Windows e seu workflow de compilação.

Utilize o repositório GOWPS3 já conectado ao GitHub.

Não fique apenas no planejamento: implemente, compile, execute os testes e gere o ZIP.

**Quando o analisador estiver pronto, forneça o link de download e as instruções para selecionar o EBOOT.BIN no meu computador.**

Depois que eu executar a análise, utilizaremos os resultados para escolher as primeiras funções reais do God of War III a serem recompiladas.

**META FINAL:** construir progressivamente `GOW3_PS3_NATIVE.exe`, um aplicativo Windows independente do RPCS3, baseado em recompilação estática e runtime próprio, sem redistribuir arquivos proprietários do jogo.
# Instalação — em preparação

> **Ainda não há versão pública.** Esta página descreve o fluxo **planejado** para o primeiro beta. Tudo aqui está em
> análise ou implementação e pode mudar até o lançamento.

## Como vai funcionar

O beta seguirá o modelo dos projetos sérios de recompilação: o programa distribuído **não contém nada do jogo**. O jogo é
montado no PC de cada pessoa, uma única vez, a partir dos arquivos da cópia dela.

```
 Fase 1 — o jogador prepara (uma vez)          Fase 2 — GOW3 Launcher (o nosso programa)
 ─────────────────────────────────────          ──────────────────────────────────────────
 • cópia do jogo (pasta ou ISO decifrada)   ──► 1. confere o PC (processador, Vulkan, espaço)
 • arquivos compatíveis do jogo e da            2. guia a instalação do Visual Studio Build Tools
   biblioteca do firmware, preparados pelo      3. recebe a pasta do jogo e os arquivos compatíveis
   próprio jogador com as ferramentas dele      4. identifica a versão e confere os arquivos
                                                5. monta o jogo: traduz, gera os dados locais e compila
                                                6. Jogar
```

O launcher **não decifra nada** e não aciona ferramentas que decifrem. Ele trabalha com arquivos compatíveis fornecidos
pelo jogador. A forma de orientar essa preparação, em linguagem simples e com links para documentação oficial de
terceiros, está sendo definida 📋.

## O que o jogador vai precisar (previsto)

| Item | Situação |
|---|---|
| Cópia própria do God of War III | obrigatória. Versões suportadas: BCES00510 (europeia, versão 01.00) validada no PC de desenvolvimento; outras edições em validação ❔ |
| Processador com AVX2 e FMA | obrigatório (o código traduzido usa essas instruções) |
| Placa de vídeo com Vulkan e driver atualizado | obrigatório |
| Windows 64 bits | obrigatório |
| Visual Studio Build Tools (Microsoft) | necessário para a montagem; o launcher mostrará o link oficial e conferirá a instalação 📋 |
| Espaço em disco e tempo de montagem | a medir 📋 |

## O que nunca vem no pacote

O executável do jogo gerado no PC do jogador, arquivos do jogo, firmware, a biblioteca libsre, chaves, saves e qualquer
dado gerado a partir do jogo.

## Estado

| Etapa | Situação |
|---|---|
| Beta pessoal portátil (uso do Celso, para testes em outros PCs dele) | 🧪 em andamento |
| Análise de viabilidade do instalador público | 🧪 em andamento |
| Instalador público (GOW3 Launcher) | 📋 planejado |
| Teste em Windows limpo e em PCs de terceiros | ❔ não feito |
| Lançamento | 📋 depende dos testes e da conferência das licenças |

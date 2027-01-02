# Instalação — em preparação

> **Ainda não há versão pública.** O primeiro beta será lançado mais tarde, na seção *Releases* deste repositório. Esta
> página descreve o fluxo do **GOW3 Launcher**, que está em teste desde 01/01/2027 (versões 0.1 a 0.4, nenhuma publicada).
> Tudo aqui pode mudar até o lançamento.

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
pelo jogador (o `EBOOT.ELF` do jogo e a biblioteca `libsre.prx` do firmware), que ele só lê. A forma de orientar essa
preparação, em linguagem simples e com links para documentação oficial de terceiros, está sendo definida 📋.

No fim da montagem vem o **preparo**: o launcher abre o jogo sozinho algumas vezes, por cerca de 20 minutos, para gerar os
dados de otimização. Ele é obrigatório: sem ele o jogo fica muito lento, e o launcher não libera "Jogar".

## O que o jogador vai precisar (versão de teste)

| Item | Situação |
|---|---|
| Cópia própria do God of War III, em pasta (a que contém `PS3_GAME`) | obrigatória. O primeiro beta fica limitado à edição **BCES00510 (europeia), versão 01.00**. Outras edições não funcionam hoje ❔ |
| Processador com AVX2 e FMA | obrigatório (o código traduzido usa essas instruções) |
| Placa de vídeo com Vulkan e driver atualizado | obrigatório |
| Windows 10 ou 11, 64 bits | obrigatório |
| Visual Studio Build Tools 2022 (Microsoft, gratuito) | necessário para a montagem; o launcher confere a instalação e mostra o link oficial ✅ |
| Microsoft Visual C++ 2015-2022 (x64) | obrigatório |
| FFmpeg, para os vídeos | não vem no pacote de teste; sem ele, os vídeos ficam com a tela preta. A solução para o beta está em definição 📋 |
| Espaço em disco | cerca de 12 GB livres, além do jogo |
| Tempo de montagem | ~33 min do zero, incluindo o preparo, num Ryzen 9 5950X; em outros PCs, a medir |

## Onde ficam os arquivos

Tudo o que é do jogador fica em `%LOCALAPPDATA%\GOW3Launcher`: saves e troféus em `gamedata`, o jogo montado em `jogo`, a
montagem em `montagem` e os logs em `logs`. Atualizar o launcher não apaga os saves. O que o launcher gera é feito a
partir do jogo de cada pessoa e **não deve ser compartilhado**.

## O que nunca vem no pacote

O executável do jogo gerado no PC do jogador, arquivos do jogo, firmware, a biblioteca libsre, chaves, saves e qualquer
dado gerado a partir do jogo.

## Estado

| Etapa | Situação |
|---|---|
| Beta pessoal portátil (uso do Celso, para testes em outros PCs dele) | ✅ congelado em 30/12/2026 |
| Análise de viabilidade do instalador público | ✅ concluída em 01/01/2027: viável com condições |
| GOW3 Launcher (instalador público) | 🧪 em teste: montagem, jogo, saves, cancelamento e retomada conferidos num PC |
| Desempenho do jogo montado pelo launcher | 🧪 ~6% a 7% abaixo da versão de desenvolvimento (preliminar); em investigação |
| Teste em Windows limpo e em PCs de terceiros | ❔ não feito |
| Lançamento | 📋 depende dos testes e da conferência das licenças |

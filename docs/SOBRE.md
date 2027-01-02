# Sobre o projeto

## O que é

O God of War III foi feito para o processador Cell do PlayStation 3: um núcleo PowerPC (o **PPU**) e seis núcleos
vetoriais auxiliares (as **SPUs**) com memória própria. Emuladores como o RPCS3 traduzem esse código enquanto o jogo
roda. Este projeto faz a tradução **antes**: o código do jogo vira código nativo do PC, compilado uma vez, e roda
diretamente no processador.

O objetivo é uma versão de PC que rode o jogo completo com boa fluidez, a partir da cópia do próprio jogador.

## Objetivos

| Objetivo | Situação |
|---|---|
| Rodar o jogo nativamente no Windows | ✅ roda; abertura, menu, combate e saves funcionam nas áreas testadas |
| 30 quadros reais por segundo | ✅ alcançado em 04/12/2026 |
| 45 quadros reais por segundo | 📋 em aberto |
| 60 quadros reais por segundo (meta da versão 1.0) | 📋 em aberto |
| Campanha completa validada | ❔ testada até a Tumba de Ares |
| Instalação simples para o público | 🧪 GOW3 Launcher em teste; o primeiro beta será lançado mais tarde — veja [instalação](INSTALACAO.md) |

"Quadros reais" significa quadros efetivamente desenhados pelo jogo, sem geração de quadros nem contagem dupla.

## Princípios

- **Nada do jogo é distribuído.** Nem arquivos do disco, nem executáveis gerados a partir deles, nem firmware, nem
  chaves. O jogo é montado no PC de cada pessoa, a partir da cópia dela.
- **Sem contorno de proteções.** O programa público não decifra arquivos; ele trabalha com arquivos compatíveis fornecidos
  pelo jogador.
- **Licenças respeitadas.** Cada componente de terceiros tem origem, commit e licença registrados. Código sob GPL-3.0 de
  outros projetos serve só como inspiração, nunca é copiado, porque o projeto é GPL-2.0-only.
- **Honestidade nos resultados.** "Compila" não é "funciona". Números só são publicados depois de medidos, com máquina,
  cena e data. Resultados inconclusivos são registrados como inconclusivos.

## Como o trabalho é conduzido

O Celso define os objetivos, toma as decisões e testa o jogo. O desenvolvimento é feito com auxílio do Claude, da
Anthropic, em duas frentes: uma que executa o trabalho no PC de desenvolvimento (compilação, testes e medições) e outra
que revisa os resultados, pesquisa outros projetos e ajuda a escrever as instruções de trabalho.

Cada mudança passa por um protocolo antes de entrar: hipótese registrada antes de medir, verificação de exatidão, testes
de estabilidade e comparação estatística contra a versão de referência. Detalhes em [testes e método](TESTES_E_METODO.md).

## Projetos relacionados

O projeto se apoia diretamente no [ps3recomp](https://github.com/sp00nznet/ps3recomp) e no renderizador do
[RPCS3](https://github.com/RPCS3/rpcs3), e tem como principal referência o
[God of War: Ascension para PC](https://github.com/arnaldolima1/gow-ascension-pc), de Arnaldo Lima. A lista completa
está em [créditos e licenças](CREDITOS_E_LICENCAS.md).

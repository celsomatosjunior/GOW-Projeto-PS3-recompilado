# Créditos e licenças

## Condução

Projeto idealizado e conduzido pelo **Dr. Celso Matos Junior**, com desenvolvimento auxiliado pelo **Claude**, da
Anthropic.

## Base do projeto

| Componente | Autoria | Licença | Como é usado |
|---|---|---|---|
| [ps3recomp](https://github.com/sp00nznet/ps3recomp) | sp00nznet (Ned Heller) e colaboradores | MIT | o recompilador, o runtime e as bibliotecas do sistema; as mudanças do projeto são aplicadas como patches sobre uma versão fixada |
| Renderizador RSX do [RPCS3](https://github.com/RPCS3/rpcs3) | equipe e colaboradores do RPCS3 | GPL-2.0 | desenha a imagem (Vulkan), incorporado ao executável por uma ponte |
| Ponte do RSX e componentes do ps3kit | **Arnaldo Lima** | GPL-2.0 (pasta da ponte) e MIT (demais componentes), conforme o `gpu/README.md` e o `LICENSE` do ps3kit (commit `2e972569`); o `LICENSE` é o texto MIT herdado do ps3recomp, sem aviso próprio em nome do Arnaldo | integração do RSX do RPCS3 ao runtime, ganchos do GCM, memória de vídeo, gravação e reprodução de trabalhos das SPUs |
| [God of War: Ascension para PC](https://github.com/arnaldolima1/gow-ascension-pc) | **Arnaldo Lima** e colaboradores (incluindo otavix010) | MIT | modelo e principal referência técnica; ideias e trechos adaptados com origem registrada |
| Componente de índices da EDGE (`ascension-native`) | **Arnaldo Lima** | uso no projeto autorizado diretamente pelo autor (ver abaixo); o repositório de origem ainda não tem arquivo `LICENSE` | descompressão de índices da EDGE; créditos e origem preservados |
| Dear ImGui | Omar Cornut e colaboradores | MIT | via ponte do RSX |
| glslang, asmjit, stb, Vulkan Memory Allocator | respectivos autores | BSD-3-Clause e outras; Zlib; MIT/domínio público; MIT | dependências do renderizador |
| Python | Python Software Foundation | PSF (com a libffi, MIT) | executa o montador do launcher; vai só com os módulos usados, sem OpenSSL nem SQLite |
| FFmpeg | projeto FFmpeg | LGPL ou GPL, conforme a compilação | decodificação dos vídeos do jogo, como bibliotecas dinâmicas; não vem nos pacotes de teste, e a forma de obtê-lo no beta está em definição |
| Decodificador AT3 | derivado do FFmpeg | LGPL-2.1 | áudio ATRAC do jogo, no runtime |

## Autorização de Arnaldo Lima

Arnaldo Lima autorizou o uso, a adaptação e a publicação, no projeto, dos componentes dele aqui incorporados, com os
créditos devidos. O ps3kit original completo não é republicado. Os créditos dele e de todos os colaboradores são
mantidos nos arquivos adaptados, nesta página e no programa.

Sobre o componente `ascension-native`:

> O uso do componente `ascension-native` neste projeto foi autorizado diretamente por Arnaldo Lima, conforme confirmação
> do mantenedor Celso Matos. Seus créditos e a origem do componente devem ser preservados. A inclusão de um arquivo
> `LICENSE` no repositório de origem, pelo próprio Arnaldo, é a forma prevista de registrar publicamente os termos dessa
> autorização.

- **Autorização:** já concedida pelo autor.
- **Formalização pública dos termos:** prevista por um arquivo `LICENSE` incluído pelo próprio Arnaldo no repositório de
  origem. Este projeto não define esses termos nem escolhe uma licença em nome dele.
- As obrigações de licença dos demais componentes (ps3recomp, RPCS3, ps3kit e os outros desta página) continuam valendo
  e são tratadas separadamente.

## Referências e inspiração (sem cópia de código)

| Projeto | Licença | O que inspirou |
|---|---|---|
| [SpartanPort](https://github.com/FelipePrado0/SpartanPort), de Felipe Prado | GPL-2.0-or-later | organização da pasta da GPU e ideias para o launcher antigo |
| Fork do ps3recomp usado pelo *Demon's Souls* nativo (JonathanDC64) | MIT | ideias de desempenho e de leitura de controles; registro honesto de resultados |
| Hookshot, Longshot (Zelda: Ocarina of Time, Switch 2), Project ReLink, HeyListen | GPL-3.0 | só princípios: montagem local a partir da cópia do jogador, organização do envio à GPU. Nenhum código copiado, por incompatibilidade de licença |
| N64Recomp, Zelda 64: Recompiled, Unleashed Recompiled, XenonRecomp | MIT ou GPL-3.0 | referências de método e de distribuição |
| VODKA | GPL-3.0 | princípios de agendamento (acordar depois de soltar travas) |
| Wiki do RPCS3 | — | lista de seriais e configurações conhecidas do jogo |

## Licença do projeto e do executável

- Código e documentação deste projeto: **GPL-2.0-only** ([LICENSE](../LICENSE)).
- Como o executável liga o renderizador do RPCS3 (GPL-2.0), o executável resultante também fica sob GPL-2.0.
- O pacote do launcher distribui componentes sob GPL e, por isso, leva junto os fontes correspondentes (`fontes.zip`), os
  textos de cada licença e o SHA-256 de cada arquivo. O executável do jogo nunca é distribuído: ele é gerado no PC de cada
  jogador. Tudo isso será conferido de novo no pacote final, antes da publicação 🧪.
- Código sob GPL-3.0 de outros projetos nunca é incorporado.

## Marcas

God of War e PlayStation são marcas da Sony Interactive Entertainment. Este é um projeto de fã, sem vínculo com a Sony ou
a Santa Monica Studio.

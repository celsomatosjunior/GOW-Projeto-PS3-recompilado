<p align="center">
  <img src="assets/GOW3_capa_README_1280x720.png"
       alt="God of War III — Recompilação Nativa — Celso Matos Junior"
       width="900">
</p>

🇧🇷 **Português** | 🇺🇸 [English](README.en.md)

# God of War III — Recompilação Nativa para PC

Projeto independente de **recompilação estática** de **God of War III**, originalmente lançado para PlayStation 3, com o
objetivo de executá-lo nativamente no Windows, preservando sua identidade original e explorando o potencial do hardware
moderno.

Idealizado e conduzido pelo **Dr. Celso Matos Junior**, com desenvolvimento auxiliado por inteligência artificial e
fundamentado no trabalho de diversos desenvolvedores e projetos da comunidade, em especial:

- **[ps3recomp](https://github.com/sp00nznet/ps3recomp)**, de sp00nznet (Ned Heller) e colaboradores: a base de
  recompilação, o runtime e as ferramentas;
- **equipe do [RPCS3](https://github.com/RPCS3/rpcs3)**: o renderizador RSX reaproveitado e a referência de comportamento
  do jogo;
- **Arnaldo Lima**, autor do [God of War: Ascension para PC](https://github.com/arnaldolima1/gow-ascension-pc), cujo
  trabalho foi adaptado para a ponte de integração do renderizador RSX.

Créditos completos, autorizações e licenças: [Créditos e licenças](docs/CREDITOS_E_LICENCAS.md).

> **Este repositório não distribui o jogo, firmware, chaves, saves ou executáveis gerados a partir do jogo.** Cada
> jogador deverá utilizar sua própria cópia legal.

---

## Download e situação do beta

**Beta em preparação. Ainda não há versão para baixar.**

A primeira versão beta pública será disponibilizada na seção **Releases** deste repositório, após a conclusão dos testes
e validações necessários. Versões ou cópias encontradas em outros lugares não são deste projeto.

O beta virá como o **GOW3 Launcher**, um programa que monta o jogo no PC de cada jogador, a partir da cópia dele. O
launcher não traz nem decifra arquivos do jogo, e o primeiro beta ficará limitado à edição **BCES00510 01.00**. Como vai
funcionar e o que será necessário: [Instalação](docs/INSTALACAO.md).

---

## Sobre o autor e a origem do projeto

Tenho 47 anos e sou gamer desde os tempos do Atari 2600. Tive o privilégio de acompanhar a evolução dos videogames,
geração após geração, e, apesar das responsabilidades da vida adulta, nunca deixei de jogar.

Sou um grande fã da série God of War, e God of War III é meu jogo favorito de todos os tempos. Durante anos, esperei que
esse clássico recebesse uma versão nativa para PC. Enquanto acompanhava o surgimento de diversos projetos de
recompilação, decidi assumir pessoalmente esse desafio.

O que começou como um sonho transformou-se em meses de intenso trabalho, pesquisa, descobertas e conquistas.

Meu objetivo é preservar God of War III exatamente como aprendi a amá-lo no PlayStation 3, em sua essência original,
permitindo que seja experimentado com a qualidade visual e a fluidez que o hardware moderno pode oferecer.

Este projeto é, acima de tudo, uma homenagem de um eterno gamer ao seu jogo favorito.

---

## Estado atual — onde estamos (02/01/2027)

| Área | Situação |
|---|---|
| Recompilação do código PPU | ✅ todo o executável: 11.482 funções traduzidas |
| Programas das SPUs | ✅ os programas e módulos de trabalho usados nas cenas testadas |
| Abertura, vídeos, menus, combate e saves | ✅ funcionam nas áreas testadas |
| Gráficos | ✅ renderizador RSX do RPCS3 (Vulkan), integrado por uma ponte |
| Progressão da campanha | ❔ testada até a Tumba de Ares; a campanha completa ainda não foi validada |
| GOW3 Launcher (instalação pública) | 🧪 em teste; versões 0.1 a 0.4, nenhuma publicada |
| Meta de desempenho | 60 FPS reais, sem geração de quadros |

### Desempenho: referência de desenvolvimento e pacote

Os dois resultados abaixo vêm de situações diferentes e **não devem ser confundidos**.

**Referência de desenvolvimento** — o jogo compilado no PC de desenvolvimento (Ryzen 9 5950X e Radeon RX 9070 XT), com
dados que hoje só são gerados lá:

| Medição | Horda de Gaia | Início de Gaia |
|---|---|---|
| 23/12/2026, janela de 120 s (protocolo v1.4) | **39,5 FPS reais** | **39,9 FPS reais** |
| Desde 30/12/2026, janela curta (benchmark v1.5), com a EDGE em 4 SPUs | ~38,4 FPS | ~37,5 FPS |

As duas janelas medem trechos diferentes e não se comparam entre si. Detalhes em [Desempenho](docs/DESEMPENHO.md).

**Pacote do launcher** — o jogo montado pelo GOW3 Launcher ainda não chega à referência. Numa comparação preliminar de 6
pares por cenário (02/01/2027), ficou cerca de **6% a 7% abaixo**. É um indício, não a medição oficial; as diferenças
entre os dois estão sendo medidas uma a uma.

Os números valem para essa máquina, esses cenários e essas datas, e não são garantia para outro PC.

### Limitações conhecidas

- A placa de vídeo parou de responder algumas vezes durante os testes; a origem ainda não foi determinada.
- Há uma travada rara na abertura, ainda sem causa conhecida.
- O launcher só foi testado num PC; Windows limpo, outros PCs e controles físicos ainda não foram testados.
- Sem o FFmpeg, os vídeos ficam com a tela preta; a forma de obtê-lo no beta está sendo definida.

Lista completa: [Problemas conhecidos](docs/PROBLEMAS_CONHECIDOS.md).

### Andamento do launcher

Já conferido num PC: montagem do zero em cerca de 33 minutos, jogo e saves, 30 inicializações, cancelamento e retomada,
e o jogo numa pasta com acento (um defeito que travava o combate nesse caso foi corrigido). Em andamento: investigar a
diferença de desempenho, exigir a prova de que o preparo obrigatório foi concluído antes de liberar "Jogar", resolver os
vídeos e validar o pacote final. O que falta para o beta: [Próximos passos](docs/PROXIMOS_PASSOS.md).

---

## Nossos objetivos

- Executar God of War III nativamente no PC.
- Preservar a fidelidade artística e a jogabilidade original.
- Alcançar resoluções superiores e maiores taxas de quadros.
- Atingir 60 FPS reais, sem depender de geração de quadros.
- Aprimorar continuamente a estabilidade, o desempenho e a compatibilidade.
- Proporcionar uma experiência de instalação simples e acessível.

**Primeiro, fidelidade, funcionamento e estabilidade:** lógica correta, imagem fiel, controles confiáveis, vídeos e áudio,
saves preservados, progressão validada em toda a campanha e instalação que funcione fora do PC de desenvolvimento.

**Depois, desempenho e recursos modernos:** 45 e 60 quadros reais por segundo; mais tarde, resoluções maiores, opções
gráficas e de controle e outras proporções de tela. Esses itens são objetivos, não recursos entregues. Subir a taxa de
quadros, por exemplo, exige conferir física, animações e o tempo do jogo.

No futuro, a intenção é aproveitar essa base nos demais God of War do PlayStation 3. Hoje, o único título em
desenvolvimento é o God of War III, e não há suporte a nenhum outro.

---

## O que estamos construindo

O PlayStation 3 usa o processador **Cell**: um núcleo principal PowerPC, o **PPU**, e seis processadores auxiliares, as
**SPUs**, cada uma com memória própria. Emuladores como o RPCS3 traduzem esse código enquanto o jogo roda. Aqui a tradução
é feita **antes**: o código do jogo vira código C/C++, que é compilado uma vez para Windows x64 e roda direto no
processador do PC. Isso é a **recompilação estática**.

Traduzir o código não basta. É preciso também um **runtime**, a camada que faz o papel do console: os serviços do sistema
que o jogo usa, o agendamento das tarefas das SPUs (SPURS e os trabalhos da biblioteca gráfica EDGE), a memória, a
sincronização entre os processadores, os controles, os vídeos e os saves.

A imagem é desenhada pelo renderizador **RSX** do RPCS3, em Vulkan, que recebe os comandos gráficos do jogo recompilado.

Como tudo isso se encaixa: [Arquitetura](docs/ARQUITETURA.md).

---

## Qual é a relação com o RPCS3?

O projeto tem engenharia própria e não é uma interface para abrir o jogo no emulador.

- **Código do jogo:** o código do PPU e das SPUs roda **recompilado**, como programa nativo do PC. Não é emulado.
- **Renderizador reaproveitado:** a imagem é desenhada pelo renderizador RSX do RPCS3. **O renderizador RSX do RPCS3 é
  integrado por uma ponte adaptada do trabalho de Arnaldo Lima.**
- **Referência de comportamento:** o RPCS3 serve de referência para comparar comportamento, imagem e desempenho.

O programa público não decifra arquivos nem aciona ferramentas que decifrem: o jogador fornece os arquivos compatíveis já
preparados por ele.

---

## Trajetória e principais marcos

| Quando | Marco |
|---|---|
| Outubro de 2026 | Launcher sobre o RPCS3, auditoria do ps3recomp e analisador do executável |
| 28–29/10/2026 | Jogo inteiro traduzido e compilado; primeira execução nativa: logo, abertura, menu e primeira fase |
| Novembro de 2026 | Ponte do RSX do RPCS3, executor próprio das tarefas das SPUs, núcleos nativos da EDGE, correções de sincronização, saves |
| 04/12/2026 | 30 quadros reais por segundo alcançados |
| 09–11/12/2026 | Benchmark novo e congelado, com dois cenários de Gaia |
| 17/12/2026 | Executor nativo da lista ModelServerPrep (wid 4): ~39,2 FPS nos dois cenários |
| 23/12/2026 | Comandos enviados à GPU a cada 250 desenhos: 39,5 e 39,9 FPS; correção de uma travada rara na abertura |
| 30/12/2026 | EDGE em 4 SPUs (+1,3% e +2,0%); encerramento limpo; beta pessoal congelado |
| 01–02/01/2027 | GOW3 Launcher: análise de viabilidade e versões de teste 0.1 a 0.4, nenhuma publicada |

Linha do tempo completa: [Histórico e evolução](docs/EVOLUCAO.md). Tentativas que não ajudaram:
[Tentativas descartadas](docs/TENTATIVAS_DESCARTADAS.md).

---

## Como verificamos

Cada mudança passa por etapas antes de entrar: hipótese e critério registrados antes de medir; conferência de exatidão
(comparação com a versão traduzida e reprodução de trabalhos gravados das SPUs); 30 inicializações ou mais; comparação A/B
no jogo, com 60 pares por cenário e critério fixado antes; testes longos e conferência de saves e de imagem. Cada mudança
entra com uma chave para desligá-la.

Limites das conclusões:

- compilar não é funcionar;
- um resultado vale só para o que foi testado: a máquina, os cenários e a data;
- "nenhuma diferença detectada" não prova igualdade, e um resultado inconclusivo fica registrado como inconclusivo;
- hoje há uma única máquina de medição.

Detalhes: [Testes e metodologia](docs/TESTES_E_METODO.md).

---

## Documentação

- [Sobre o projeto](docs/SOBRE.md)
- [Histórico e evolução](docs/EVOLUCAO.md)
- [Arquitetura e funcionamento](docs/ARQUITETURA.md)
- [Desempenho e benchmarks](docs/DESEMPENHO.md)
- [Testes e metodologia](docs/TESTES_E_METODO.md)
- [Tentativas descartadas](docs/TENTATIVAS_DESCARTADAS.md)
- [Problemas conhecidos](docs/PROBLEMAS_CONHECIDOS.md)
- [Instalação](docs/INSTALACAO.md)
- [Controles, saves e logs](docs/CONTROLES_SAVES_LOGS.md)
- [Próximos passos](docs/PROXIMOS_PASSOS.md)
- [Créditos e licenças](docs/CREDITOS_E_LICENCAS.md)
- [Relatar problemas](docs/RELATAR_PROBLEMAS.md)
- [Fontes da documentação](docs/FONTES.md)

**Legenda usada nos documentos:** ✅ concluído e validado · 🧪 em teste ou experimental · 📋 planejado · ❔ não testado.

### Princípios do projeto

- Respeito à obra original e aos seus criadores.
- Transparência nos resultados e nas limitações.
- Validação técnica de cada avanço anunciado.
- Reconhecimento dos desenvolvedores e projetos que contribuíram para esta iniciativa.
- Respeito às licenças e aos direitos autorais.
- Nenhuma distribuição de arquivos proprietários do jogo ou firmware, nem de chaves.
- O programa público não decifra arquivos do jogo.

### Créditos

- **[ps3recomp](https://github.com/sp00nznet/ps3recomp)**, de sp00nznet (Ned Heller) e colaboradores: base de
  recompilação, runtime e ferramentas (MIT).
- **[RPCS3](https://github.com/RPCS3/rpcs3)**, equipe e colaboradores: renderizador RSX reaproveitado e referência de
  comportamento (GPL-2.0).
- **Arnaldo Lima**: a ponte de integração do RSX e componentes do `ps3kit`, adaptados com a autorização dele, e o
  [God of War: Ascension para PC](https://github.com/arnaldolima1/gow-ascension-pc), principal referência técnica do
  projeto. O uso do componente `ascension-native` foi autorizado diretamente por ele.
- **Autores das demais dependências e referências**, identificados em [Créditos e licenças](docs/CREDITOS_E_LICENCAS.md).

Desenvolvimento auxiliado pelo **Claude, da Anthropic**, sob direção e acompanhamento do autor do projeto.

### Licença

Código e documentação do projeto sob licença **GPL-2.0-only** ([LICENSE](LICENSE)). Os componentes de terceiros
preservam suas respectivas licenças — veja [Créditos e licenças](docs/CREDITOS_E_LICENCAS.md). A licença do projeto não
abrange o jogo, o firmware nem outros conteúdos dos respectivos titulares.

God of War é uma marca da Sony Interactive Entertainment. Este é um projeto independente, desenvolvido por fãs, sem
vínculo oficial com a Sony ou a Santa Monica Studio.

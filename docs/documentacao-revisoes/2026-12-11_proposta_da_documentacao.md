> **Documento histórico (11/12/2026).** Proposta e correções que reescreveram a documentação do GOWPS3. Os links relativos referem-se à estrutura do repositório [GOWPS3](https://github.com/celsomatosjunior/GOWPS3/tree/native-recomp), não a este espelho.

# Proposta da documentação nova do GOW3 nativo (versão 2)

Rascunho para o Celso revisar antes de refazer o repositório. Cada parte abaixo é um arquivo, como ficaria no GOWPS3
(ramo `native-recomp`). Base: o repositório publicado em 11/12/2026 (`ed77353`) e o relatório de 11/12.

**É um rascunho, não um guia pronto.** As marcas **[confirmar]** são dados que só a IA local tem (arquivos do PC,
medidas posteriores a `ed77353`). Todas precisam ser resolvidas antes de publicar. Os textos de instalação foram
copiados do LEIA-ME publicado e só reorganizados; a IA local precisa conferi-los contra o código atual.

Mudanças desta versão: testes longos descritos com o tempo de combate separado; campanha descrita pelas áreas
realmente verificadas; a sequência de decisões da Tumba; receitas completas, sem "copiar de"; a instalação limpa
datada e não comparável; o critério do pacote por acúmulo; o caminho do quadro como dependências; a contagem dupla
restrita ao contador afetado; "sem diferença detectada" no lugar de "igual"; ganhos históricos não somáveis;
licenças a conferir na origem; checkout novo no lugar do `git clean -fdx`; prova do histórico por conteúdo.

Arquivos:
1. `README.md`
2. `native/docs/ESTADO_ATUAL.md` (novo)
3. `native/game/LEIA-ME.md`
4. `native/docs/ARQUITETURA.md` (novo)
5. `native/docs/MEDICOES.md` (novo)
6. `native/docs/VALIDACAO.md` (novo)
7. `native/docs/REPRODUTIBILIDADE.md` (substitui `PLANO_BUILDER.md`)
8. `native/game/HISTORICO.md` (o topo novo e o método de reorganização)
9. `native/docs/ORIGEM_COMPONENTES.md` (a seção de licenças)
10. `native/docs/IDEIAS_LONGSHOT.md` (a seção nova de resultados)
11. `native/README.md`

---
---

# ARQUIVO 1 — `README.md`

```markdown
# God of War: recompilação nativa do PS3 para PC

Projeto independente de fã, idealizado e conduzido pelo **Dr. Celso Matos Junior**, com desenvolvimento auxiliado
por inteligência artificial e contribuições da comunidade.

O projeto nasce de um sonho: trazer os **God of War do PlayStation 3 para execução nativa no PC**, preservando os
jogos e, aos poucos, aproveitando os recursos dos computadores atuais. O trabalho começou pelo **God of War III**.

> [!WARNING]
> **Em desenvolvimento experimental.** Abertura, menus, combate e saves já funcionam no GOW3 recompilado, nas áreas
> testadas. Ainda não existe uma versão beta para jogar do início ao fim.

> [!IMPORTANT]
> **Nenhum arquivo do jogo, firmware ou chave está neste repositório.** Cada pessoa usa a própria cópia do jogo.
> Projeto sem vínculo com a Sony Interactive Entertainment ou o Santa Monica Studio.

## Onde estamos (11/12/2026)

| Área | Estado |
|---|---|
| Tradução do PPU | ✔ todo o executável (11.482 funções) |
| Tradução dos SPUs | ✔ os programas e módulos de job usados nas cenas testadas |
| Abertura, vídeos e menu | ✔ |
| Gráficos | ✔ ponte com o RSX do RPCS3 (Vulkan) |
| Jogo | ◐ testado na abertura de Gaia e no combate da horda; um save do RPCS3 abre a Tumba de Ares |
| Saves | ✔ carregar, salvar, continuar depois de morrer e reabrir |
| Desempenho | ◐ ~38–39 quadros reais por segundo nos dois benchmarks de Gaia, no computador de desenvolvimento |
| Progressão contínua pela campanha | ○ não testada |
| Instalação a partir do repositório | ◐ compila e roda; não alcança ainda o desempenho do desenvolvimento |
| Beta público | ○ não disponível |

**Atenção:** os ~38–39 quadros por segundo foram medidos no computador de desenvolvimento (Ryzen 9 5950X e Radeon
RX 9070 XT), com dados que hoje só são gerados lá. Quem compila a partir deste repositório ainda não chega a esse
número. O que uma instalação limpa alcançou, e o que falta, está em
[Reprodutibilidade](native/docs/REPRODUTIBILIDADE.md).

Números, componentes ligados e problemas abertos: [Estado atual](native/docs/ESTADO_ATUAL.md).

## O que estamos construindo

O PlayStation 3 usa o processador Cell: um núcleo principal PowerPC, o **PPU**, e processadores auxiliares, os
**SPUs**. O projeto traduz esse código para C/C++, que é compilado para Windows x64, sobre o
[ps3recomp](https://github.com/sp00nznet/ps3recomp).

Isso exige muito mais do que gerar um executável. É preciso reproduzir os serviços do sistema que o jogo usa, o
gerenciamento de tarefas dos SPUs (SPURS e os jobs Wws/EDGE), a memória e a sincronização entre os processadores, os
controles, os vídeos, os saves e a comunicação com o renderizador.

Como tudo isso se encaixa: [Arquitetura](native/docs/ARQUITETURA.md).

## Qual é a relação com o RPCS3?

O projeto tem engenharia própria e não é uma interface para abrir o jogo no emulador. O código dos processadores do
jogo roda **recompilado**. Do [RPCS3](https://rpcs3.net) vêm:

- o **renderizador RSX**, ligado por uma ponte adaptada do trabalho de Arnaldo Lima;
- a **referência** de comportamento, imagem e desempenho;
- na instalação do usuário, a **conversão do EBOOT** e de bibliotecas do firmware dele.

O ramo `main` deste repositório guarda uma etapa anterior: um launcher que roda o jogo no RPCS3. Ele não é a
recompilação nativa. Veja [docs/GOW3_PS3_PC.md](docs/GOW3_PS3_PC.md).

## A trajetória até aqui

| Quando | Marco |
|---|---|
| Outubro de 2026 | Launcher sobre o RPCS3; auditoria do ps3recomp; analisador com teste diferencial contra o PowerPC original |
| 28/10 | O jogo inteiro traduzido e compilado num executável de PC |
| 29/10 | Logo, abertura com legendas em português, menu e a primeira fase na tela |
| 11/11 | Descoberta de que o contador do renderizador antigo contava cada quadro duas vezes: eram ~10 quadros reais por segundo |
| Novembro | Ponte do RSX do RPCS3, executor Wws próprio, núcleos EDGE nativos, correções de sincronização, saves |
| 17/11 → 08/12 | De ~13 para ~35,5 quadros reais por segundo na luta de referência da época |
| 09–11/12 | Benchmark novo e congelado, com dois cenários de Gaia: ~38–39 quadros reais por segundo (outro protocolo; não se compara com a linha de cima) |

Cada passo, com as medidas e os experimentos descartados: [Histórico](native/game/HISTORICO.md).

## Nosso objetivo

**Primeiro, fidelidade e funcionamento:** lógica correta, imagem fiel, controles confiáveis, vídeos e áudio, saves e
checkpoints preservados, progressão validada em toda a campanha e instalação reproduzível fora do computador de
desenvolvimento.

**Depois, desempenho e recursos modernos:** 30, 45 e 60 quadros reais por segundo; mais tarde, resoluções maiores,
opções gráficas e de controle e outras proporções de tela. Esses itens são objetivos, não recursos entregues. Subir a
taxa de quadros, por exemplo, exige conferir física, animações e tempo do jogo.

O sonho é levar essa base aos demais God of War do PS3. Hoje, o título em desenvolvimento é o God of War III.

## Como verificamos

Cada mudança passa por testes diferenciais, reprodução de jobs SPU gravados, modo de conferência ("sombra"), A/B no
jogo em pares alternados com critério fixado antes, testes longos e conferência de saves e de imagem. Compilar não é
funcionar; um resultado vale só para o que foi testado; e "nenhuma diferença detectada" não prova igualdade.
Detalhes: [Medições](native/docs/MEDICOES.md) e [Validação](native/docs/VALIDACAO.md).

## Documentação

| Documento | Para quê |
|---|---|
| [Estado atual](native/docs/ESTADO_ATUAL.md) | versão funcional, números, o que está ligado, problemas abertos |
| [Instalação e uso](native/game/LEIA-ME.md) | compilar e rodar |
| [Reprodutibilidade](native/docs/REPRODUTIBILIDADE.md) | o que é publicado, o que é gerado no PC do usuário e o que falta |
| [Arquitetura](native/docs/ARQUITETURA.md) | como o sistema funciona |
| [Medições](native/docs/MEDICOES.md) | como medimos e decidimos |
| [Validação](native/docs/VALIDACAO.md) | o que foi testado e o que falta |
| [Histórico](native/game/HISTORICO.md) | o diário do projeto |
| [Origem dos componentes](native/docs/ORIGEM_COMPONENTES.md) | código de terceiros e licenças |

### Ramos

- **`native-recomp`:** o trabalho de recompilação nativa.
- **`main`:** o launcher anterior sobre o RPCS3 (este README é espelhado nele).
- **`ci-logs`:** relatórios da integração contínua.

## Arquivos do jogo e dados do usuário

Este repositório não distribui arquivos do jogo, firmware, chaves, saves, nem executáveis ou fontes gerados a partir
do código do jogo. Tudo isso é preparado no computador do usuário, com os arquivos dele. O verificador
[`check_no_game_data.py`](native/tools/check_no_game_data.py) roda a cada envio e ajuda a impedir uma publicação
acidental; ele não substitui a revisão do que é enviado.

## Créditos

- **[ps3recomp](https://github.com/sp00nznet/ps3recomp)**: base de recompilação, runtime e ferramentas.
- **Arnaldo Lima**: parceria, contribuições e código compartilhado com autorização (`ps3kit`, `ascension-native`).
- **[God of War: Ascension para PC](https://github.com/arnaldolima1/gow-ascension-pc)**: referência importante.
- **[RPCS3](https://github.com/RPCS3/rpcs3)**: o renderizador RSX da ponte e a referência de comportamento.
- **[Unicorn](https://www.unicorn-engine.org/) e [QEMU](https://www.qemu.org/)**: execução de referência nos testes.
- **[SpartanPort](https://github.com/FelipePrado0/SpartanPort)**, de Felipe Prado: referência de arquitetura e de
  experiência de uso.
- Os autores das demais dependências, no [inventário de componentes](native/docs/ORIGEM_COMPONENTES.md).

Desenvolvimento auxiliado pelo **Claude, da Anthropic**, sob direção e acompanhamento do autor do projeto.

## Licença e aviso

O código deste repositório é distribuído sob **GPL-2.0-only** ([LICENSE](LICENSE)), respeitadas as licenças dos
componentes de terceiros. A licença não abrange os jogos, o firmware nem outros conteúdos dos respectivos titulares.

Projeto independente de fã, sem vínculo, patrocínio ou aprovação da Sony Interactive Entertainment ou do Santa
Monica Studio. **God of War e suas marcas pertencem aos respectivos titulares.**
```

---
---

# ARQUIVO 2 — `native/docs/ESTADO_ATUAL.md` (novo)

```markdown
# Estado atual do GOW3 nativo

**Atualizado em 11/12/2026.** Esta é a fonte do estado atual. Medidas antigas ficam no
[HISTORICO](../game/HISTORICO.md), com a data e o protocolo da época.

## 1. Versão funcional

| Item | Valor |
|---|---|
| Ramo do GOWPS3 | `native-recomp` |
| Executável de referência | `est10` (= sk2), hash `61760244f190e85f` |
| ps3recomp | base 4e8f3ca8 (v0.18.0) + `native/ps3recomp-gow3.patch`, `-gpu-1.patch`, `-gpu-2.patch` |
| Ramo local do ps3recomp | [confirmar o nome atual] |
| Máquina das medidas | Ryzen 9 5950X, Radeon RX 9070 XT |

## 2. Desempenho no computador de desenvolvimento

Protocolo v1.4 ([MEDICOES](MEDICOES.md)), cache de shaders quente, executável `est10`.

| Cenário | Média (q/s reais) | 1% low | p99 (ms) | Quadros ≥ 50 ms por rodada | Medida |
|---|---|---|---|---|---|
| Horda de Gaia (save congelado) | 38,06 | 16,0 | [confirmar] | 20,5 | série cc1, 15 rodadas, 10/12 |
| Início de Gaia, Novo Jogo, God | 38,27 | 23,7 | [confirmar] | 5,4 | série cc1, 15 rodadas, 10/12 |

Ruído medido por A/A: menor diferença detectável ~0,98 q/s na horda e ~0,85 q/s no início de Gaia. Os A/A não
detectaram diferença sistemática nas condições testadas; isso não prova ausência de viés.

## 3. Uma instalação a partir do repositório

**O desenvolvimento chegar a ~38–39 q/s não significa que qualquer pessoa reproduz esse número com o repositório.**

O último teste de instalação limpa é de **02/12/2026**, na máquina de desenvolvimento, com o protocolo de então
(quadros reais, luta de referência da época [confirmar a cena]):
- sem os passos de geração: ~1,9 q/s;
- com os passos `sementes` e `executor`: ~19 q/s.

Esses números não são uma medição atual, não garantem o resultado em outro PC e **não se comparam diretamente** com
os 38–39 da v1.4. Depois de 02/12 entraram no padrão mudanças que dependem de dados ainda sem gerador. Detalhes em
[REPRODUTIBILIDADE](REPRODUTIBILIDADE.md).

## 4. O que limita o quadro

- O quadro (~26 ms) depende de esperas entre o PPU e as listas de jobs dos SPUs. As dependências e sobreposições
  observadas estão em [ARQUITETURA §8](ARQUITETURA.md#8-o-caminho-de-um-quadro).
- No teste de sensibilidade de 07/12 (cada lista desacelerada de propósito, 3 rodadas), a EDGE foi a que mais pesou,
  seguida da `ModelServerPrep`.
- **Início do combate em Gaia** (os primeiros 30 s, ~36 q/s contra ~39 no resto):
  - a thread principal do PPU limita esse trecho: +3 ms por quadro nela derrubam o trecho de 35,8 para 32,6 q/s
    (t −6,95);
  - um perfil apontou três funções de colisão contra o cenário (func_00247E5C, 00293A88 e 00293BF0), de ~0,45 para
    ~2,1 ms por quadro [confirmar: se esse perfil usou a janela invalidada abaixo; se usou, está a refazer];
  - a sensibilidade prova que o PPU limita o trecho; **não** prova que essas três funções explicam toda a diferença;
  - não apareceram como causa: shaders, a lista wid 6, o `vperm` sozinho;
  - **invalidado:** a diferença de +1,9 ms entre o início e o resto do combate, do rastro de 10/12, cujo "depois"
    caiu num trecho de vídeo (`cellVdec`).

## 5. Ligado por padrão

Alguns padrões só valem quando o jogo é rodado pelo `gow3_build.py --passos rodar`, que define as variáveis (marcados
com **rodar**). Quem roda o executável direto precisa defini-las. [confirmar no código a lista completa do `rodar`]

| O quê | Como desligar |
|---|---|
| RSX do RPCS3 (ponte `gpu/`) | `PS3_RSX=live` volta ao live draw D3D12 |
| Executor Wws próprio nas listas EDGE | `GOW3_WWS_EXEC=0` |
| GETs do módulo EDGE sem o caminho do canal | `GOW3_WWS_ATALHO=0` |
| Módulo SPU independente de posição traduzido (com `--spu-pic`) | `SPU_PIC=0` (`SPU_PIC=2` = sombra) |
| **rodar:** listas EDGE e RenderJobs em até 3 SPUs, BatchJobList em até 2 (`SPURS_MAXCONT_WID=8:3,9:3,10:3,7:3,5:2`) | valor vazio |
| **rodar:** instância SPURS "Little" com 2 SPUs (`SPURS_NSPUS=Little:2`) | valor vazio |
| DMA de SPU em página protegida pelo RSX, mas existente (MLAA) | `SPU_DMA_PROT_OK=0` |
| Entrada enxuta do desvio indireto nos jobs SPU | `SPU_IB_LEAN=0` |
| AVX2/FMA no código PPU (bit a bit igual) | `--sem-ppu-avx2` |
| Relatórios e labels do RSX dentro do lock de linha | `PS3_RSX_STORE_LOCK=0` |
| PUT de SPU na FIFO com o salto-para-si da linha por último | `SPU_PUT_HOLE_ORDER=0` |
| Diagnóstico automático de FIFO, flag do RsxSync e travamento | `GOW3_DIAG=0` |
| Tradutor SPU: RZ, `--spu-vivos seguro`, `shufb-inv`, `SPU_CFLT_INT`, `SPU_FCMP_HOST`, `SPU_CFL_CVT`, rotações e gather vetoriais | — |
| Tradutor SPU: recarga após chamadas | `--no-spu-recarga` |
| Tradutor SPU: folha 912f:4C48 fundida | `--sem-fundir-folha` |
| Núcleos EDGE nativos e caminho direto do GOW3 (locais, `edge_nativo`) | — |
| PGO do runtime (perfil local) | sem `--runtime-pgo` |
| Registradores do PPU em variáveis locais (lista local, 337 funções) | sem `--ppu-reg-locais` |

## 6. Experimentos em andamento

### Pacote pa1 (experimental, fora do padrão)

Critério do pacote por acúmulo (autorização do Celso, 11/12): ver [MEDICOES §5](MEDICOES.md#5-critérios-de-decisão).

| Etapa | Estado |
|---|---|
| P1 = `vperm` por PSHUFB: exatidão sintética | ✔ 4 milhões de casos idênticos |
| P1: sombra no jogo | ✔ 0 diferenças em 272,6 milhões de chamadas (horda) e 352,3 milhões (Gaia/God) |
| P2 = núcleo nativo "E" das duas folhas de colisão: exatidão sintética | ✔ 160.000 casos |
| Build `epa1` com o gancho conferido | ✔ 11/12 18h06, hash `9350c9fb…` |
| P2: sombra na horda | em andamento às 18h06 de 11/12 [confirmar] |
| P2: sombra no Gaia/God | ○ [confirmar] |
| Conferência de imagem | ○ [confirmar] |
| Série A/B (16 pares) | ○ [confirmar] |
| Decisão e integração no padrão | ○ |

### Sem ganho demonstrado (fora do padrão)

sk3; sk3 + runtime com AVX2; `vperm` por PSHUFB sozinho; janela de medida de 60 s (reprovada); A/B dentro da mesma
execução com os ganchos EDGE (+2,8%, inconclusivo).

## 7. Problemas conhecidos

| Problema | Taxa observada | Estado |
|---|---|---|
| Primeiro zero do flag do RsxSync perdido (label 0x51 parado em 1, ~13 s) | ~1 em 400 execuções; 0 em 200 inicializações seguidas (17/11) | Aberto, com diagnóstico automático |
| Duas quedas do Vulkan na ponte do RSX | 24/11 | Aberto, sem causa conhecida |
| Sombra de borda reta no chão em algumas capturas | — | A comparar com o RPCS3 |
| O diálogo de escolha de save do sistema não é desenhado | sempre | Aberto; vale o foco inicial do jogo; `PS3_SAVEDATA_ESCOLHA` para testes |
| "Patamares" de us/job ~2x | 15/11, não se repetiram | Causa desconhecida |
| `--passos compilar` falha se o exe estiver aberto | — | Feche o exe e repita |
| O Kratos morre em testes longos sem comando | — | É o jogo |

Resolvidos (detalhes no HISTORICO): desync da FIFO (18/11); travada do label 0x51 pelo lock (16/11); nomes de save
com data errada (18/11); ordem da lista de saves (18/11); travada com as listas EDGE em 3 SPUs (25/11); DMAs do MLAA
descartados (02/12).

## 8. Frentes suspensas

**Progressão na Tumba de Ares** — sequência de decisões:
- tarde de 11/12: o Celso autorizou investigar a grade logo depois do altar "Tomb of Ares" com os saves existentes;
  a rodada tg1 foi preparada [confirmar se rodou e o resultado];
- 11/12, 17h58: o Celso mandou parar de rodar na Tumba ("não tem inimigos; é área de abrir portão") e focar só nos
  dois cenários de Gaia, até ele enviar saves novos.

Estado vigente: **suspensa**. Pendência: "progressão bloqueada na grade da Tumba de Ares; hipótese principal: o
roteiro (Círculo rápido na posição certa); não investigada até o fim no jogo".

## 9. Próximos marcos

| Marco | Estado |
|---|---|
| 30 q/s reais | ✔ passado em 04/12 (protocolo da época) |
| 45 q/s reais | ○ pendente |
| 60 q/s reais | ○ meta da missão (18/11) |
| Progressão contínua pela campanha | ○ |
| Instalação para terceiros com o desempenho do desenvolvimento | ○ |
| Beta público | ○ |
```

---
---

# ARQUIVO 3 — `native/game/LEIA-ME.md`

```markdown
# GOW3 nativo: instalação e uso

Como compilar e rodar o God of War III recompilado, a partir deste repositório e da sua própria cópia do jogo
(BCES00510, versão 01.00).

- O estado atual: [ESTADO_ATUAL](../docs/ESTADO_ATUAL.md).
- O que esta instalação alcança e o que ainda depende de dados locais: [REPRODUTIBILIDADE](../docs/REPRODUTIBILIDADE.md).
- Como o sistema funciona: [ARQUITETURA](../docs/ARQUITETURA.md).

## O que esperar

O projeto ainda é de desenvolvimento. No último teste de instalação limpa (02/12/2026, na máquina de
desenvolvimento), a **receita mínima** compilou, abriu, mostrou a abertura e o menu e rodou a fase inicial, a ~19
quadros reais por segundo com os passos de geração da seção 2.6. Isso não é garantia para outro PC e não se compara
com os números atuais do desenvolvimento. Parte do que o desenvolvimento usa ainda não tem gerador.

## 1. Pré-requisitos (Windows)

- Python 3.12 e Git.
- Visual Studio 2022 Build Tools, com "Desenvolvimento para desktop com C++" e "Ferramentas C++ do Clang":
  `winget install Microsoft.VisualStudio.2022.BuildTools --override "--quiet --wait --add Microsoft.VisualStudio.Workload.VCTools --add Microsoft.VisualStudio.Component.VC.Llvm.Clang --includeRecommended"`
- CMake e Ninja: `winget install Kitware.CMake Ninja-build.Ninja`.
- Vulkan SDK, para a ponte do RSX. Testado com o 1.4.363.0.
- FFmpeg LGPL compartilhado (DLLs), para os vídeos: `--ffmpeg <pasta com include/ e bin/>`.
- 16 GB de memória ou mais. Com menos, aumente `--arquivos`.
- O RPCS3 do usuário, para gerar o EBOOT.ELF e converter a libsre do firmware dele.

Nos comandos abaixo: `<GOWPS3>` é a pasta deste repositório; `<trabalho>` é uma pasta de trabalho sua; `<jogo>` é a
pasta do jogo; `<RPCS3>` é a pasta do seu RPCS3.

## 2. Receita mínima reproduzível

### 2.1 ps3recomp com os patches

Use um **checkout novo, numa pasta nova**. Base: ps3recomp 4e8f3ca8 (v0.18.0), o commit de
`native/PS3RECOMP_COMMIT.txt`. Os três patches já contêm o `ps3recomp-elfv1.patch`; não o aplique à parte.

    git clone https://github.com/sp00nznet/ps3recomp <trabalho>\ps3recomp
    cd <trabalho>\ps3recomp
    git checkout 4e8f3ca8
    git apply --whitespace=nowarn <GOWPS3>\native\ps3recomp-gow3.patch
    git apply --whitespace=nowarn <GOWPS3>\native\ps3recomp-gpu-1.patch
    git apply --whitespace=nowarn <GOWPS3>\native\ps3recomp-gpu-2.patch
    git clone https://github.com/KhronosGroup/glslang gpu\third_party\glslang
    git -C gpu\third_party\glslang checkout f0bd0257c308
    git clone https://github.com/asmjit/asmjit gpu\third_party\asmjit
    git -C gpu\third_party\asmjit checkout 416f7356967c

- Se um patch falhar, não reaproveite a pasta: apague-a você mesmo, depois de conferir que não guardou nada seu lá,
  e repita o clone. Um `gpu/ps3rsx.cmake` deixado por uma tentativa anterior faz o `gpu-2` falhar.
- Sem LF/CRLF uniformes, o `rsx_live_draw.c` pode diferir só no fim de linha. Isso não afeta a compilação.

### 2.2 A ponte do RSX (MSVC)

O código do RPCS3 não compila com clang-cl. Num prompt "x64 Native Tools", com o `VULKAN_SDK` definido:

    cmake -S <trabalho>\ps3recomp\gpu -B <trabalho>\gpu-build -G Ninja -DCMAKE_C_COMPILER=cl -DCMAKE_CXX_COMPILER=cl -DCMAKE_BUILD_TYPE=Release
    ninja -C <trabalho>\gpu-build ps3rsx_flip_smoke

**Toda mudança em `ps3recomp\gpu` exige compilar a ponte de novo:** o `gow3_build.py` liga a `ps3rsx.lib` pronta e
não percebe uma ponte velha.

### 2.3 EBOOT.ELF

O `gow3_build.py` acha o EBOOT.ELF sozinho: pelo `--elf`, pelo que o GOW3_Native_Analyzer já gerou (pasta `cache`
dele) ou pedindo ao seu RPCS3. O projeto não contém chaves; a conversão é feita pelo seu RPCS3.

### 2.4 SPUs

1. **Programas SPU embutidos (8).** O Edge Zlib tem texto de assert depois do código, por isso recebe `--code-end`:

       python <trabalho>\ps3recomp\tools\build_spu_workloads.py --input <trabalho>\EBOOT.ELF --lifted <trabalho>\spu --out <trabalho>\spu\spu_workloads.c --constructor --code-end spu_83b0bc054de1b6ecba6f7dfa763ea2f2bcf2535183c567607bedbeeeb037ed9a=0xAA80

2. **Policy module "Wws_Job":** um binário SPU cru, de 12.032 bytes em 0x49FF80, carregado em LS 0xA00:

       python <GOWPS3>\native\game\lift_pm.py <trabalho>\EBOOT.ELF --ps3recomp <trabalho>\ps3recomp --ea 0x49FF80 --size 12032 --fp 0x7AE3FE49074DF128 --name pm_wwsjob --out <trabalho>\spu_pm
       python <GOWPS3>\native\game\monta_spu_dir.py --programas <trabalho>\spu --pms <trabalho>\spu_pm --out <trabalho>\spu_dir

3. **Módulos de job Wws (24):**

       python <trabalho>\ps3recomp\tools\lift_jobmods.py --engine-elf <trabalho>\EBOOT.ELF --base-zero --out <trabalho>\spu_jobs --register <trabalho>\spu_jobs\jobmods_register.c

### 2.5 libsre (LLE seletivo da LFQueue)

O ps3recomp não tem `_cellSpursLFQueuePushBody`, e o consumidor da fila é o código SPU do jogo. Por isso a libsre do
firmware do usuário é recompilada no PC dele, e só a LFQueue é ligada a ela. Sem a libsre, o título vira BLES00000 e
o jogo não passa da inicialização. Nada derivado do firmware vai para o repositório.

    rem <lle> = <trabalho>\firmware\libsre_lle
    rem 1. o seu RPCS3 converte uma cópia da libsre (gera <trabalho>\firmware\rpcs3_conversao\libsre.prx)
    copy <RPCS3>\dev_flash\sys\external\libsre.sprx <trabalho>\firmware\
    python <GOWPS3>\native\tools\converte_sprx.py <trabalho>\firmware\libsre.sprx <RPCS3>\rpcs3.exe
    rem 2. imagem, funções e importações
    python <trabalho>\ps3recomp\tools\lift_prx.py <trabalho>\firmware\rpcs3_conversao\libsre.prx --base 0x30000000 --output <lle>
    rem 3. as importações viram a lista [{library,nid,stub}] de --hle-stubs
    python -c "import json,sys; d=json.load(open(sys.argv[1])); json.dump([{'library':l,'nid':n,'stub':s} for l,m in d.items() for n,s in m.items()], open(sys.argv[2],'w'))" <lle>\libsre_imports.json <lle>\libsre_hle_stubs.json
    rem 4. tradução
    python <trabalho>\ps3recomp\tools\ppu_lifter.py <lle>\libsre_image.bin --raw --base 0x30000000 --toc 0x30039AB0 --functions <lle>\libsre_functions.json --hle-stubs <lle>\libsre_hle_stubs.json --symbol-prefix libsre_ --single-file --header-name libsre_recomp.h --source-name libsre_recomp.cpp --output <lle>\lifted

O `gow3_libsre_lle.cpp` carrega o `libsre_image.bin` de junto do `.exe`, sem embutir a imagem.

### 2.6 Compilar

    python <GOWPS3>\native\game\gow3_build.py --jogo "<jogo>" --ps3recomp <trabalho>\ps3recomp --trabalho <trabalho> --pular-videos --spu-jobs <trabalho>\spu_jobs --spu-dir <trabalho>\spu_dir --ffmpeg <ffmpeg> --rsx-rpcs3 <trabalho>\gpu-build

- O build acha `<trabalho>\firmware\libsre_lle` sozinho.
- `--pular-videos` aplica a uma cópia local do EBOOT o patch que deixa o X pular os vídeos, como no RPCS3.
- Cada passo grava `logs\<passo>.log`; o andamento vai para `resumo.txt` e o estado para `estado.json`. Um passo pode
  ser repetido sozinho: `--passos compilar,rodar`.

### 2.7 Gerar os dados locais recomendados

Estes passos rodam o jogo e geram, no seu PC, dados que não vão ao repositório.

1. **Sementes dos módulos de job** (sem elas, os jobs rodam quase todos no interpretador):

       python <GOWPS3>\native\game\gow3_build.py <mesmas opções> --passos sementes --segundos-sementes 300

   Quanto mais do jogo a execução passar (abertura, fase, combate), mais entradas; rodar de novo junta as novas às
   anteriores. As sementes ficam em `<trabalho>\seeds`.

2. **Executor nativo das listas EDGE:**

       python <GOWPS3>\native\game\gow3_build.py <mesmas opções> --passos executor

   Grava `<trabalho>\wws_exec\gow3_wws_const.h`. O despejo usado (~400 MB) é apagado no fim.

3. **Recompilar:**

       python <GOWPS3>\native\game\gow3_build.py <mesmas opções> --passos projeto,compilar

Resultado observado em 02/12/2026, na máquina de desenvolvimento: ~1,9 q/s sem esses passos; ~18,6 com as sementes;
~19 com sementes e executor (0 divergências do executor). Não é garantia para outro PC.

### 2.8 Save

O jogo lê os saves em `<trabalho>\gamedata\dev_hdd0\home\00000001\savedata\`. Copie para lá os seus saves do RPCS3
(`BCES00510-USERDATA` e os `BCES00510-<data>`), mantendo as datas dos arquivos (`robocopy /COPY:DAT`). Sem o
`BCES00510-USERDATA`, o boot segue o caminho de "primeira vez". Os saves são seus e ficam só no seu PC.

### 2.9 Rodar

    python <GOWPS3>\native\game\gow3_build.py <mesmas opções> --passos rodar --segundos <s>

**Use o `rodar`:** ele define padrões (como `SPURS_MAXCONT_WID` e `SPURS_NSPUS`) que o executável sozinho não aplica.
Rodar o `GOW3Native.exe` direto, sem essas variáveis, dá menos desempenho. A lista está em
[ESTADO_ATUAL §5](../docs/ESTADO_ATUAL.md#5-ligado-por-padrão).

## 3. Configuração completa de desenvolvimento

Passos opcionais, além da receita mínima. Cada ganho foi medido numa data, sobre a base de então; **os valores não se
somam** nem valem igual sobre a base de hoje.

| Passo | Ganho medido (data, base da época) | Gerador para o usuário |
|---|---|---|
| Fusão de laços SPU (`ciclos`) | ~+0,6 q/s (02/12) | sim: `--passos ciclos --segundos-ciclos 300`, depois `projeto,compilar` |
| PGO do runtime | ~+1,1 q/s (07/12) | sim: ver abaixo |
| `--spu-pic` (módulo da BatchJobList) | +2,2 a +3,1 q/s (04/12) | **não**: a especificação ainda é feita à mão |
| `--ppu-reg-locais` | ~+0,5 q/s (26/11, 58 funções); 337 funções desde 07/12, medido junto com outra mudança | **não**: a lista vem de perfis feitos aqui |
| Ganchos EDGE nativos (`edge_nativo`) | +1,49 q/s só o skinning (08/12) | **não**: locais, não publicados |

**PGO do runtime:**
1. compile com `--runtime-pgo gerar`;
2. rode ~310 s jogando a fase, com `GOW3_PGO=170,290` e `LLVM_PROFILE_FILE=<trabalho>\pgo_rt\rt-%p.profraw`;
3. junte: `llvm-profdata merge -o <trabalho>\pgo_rt\rt.profdata <trabalho>\pgo_rt\*.profraw`;
4. recompile com `--runtime-pgo <trabalho>\pgo_rt\rt.profdata`.

## 4. Saves no jogo

Validado em 18/11 com cópias dos saves do RPCS3:
- O GOW3 pede a lista por data de modificação, decrescente, com o foco no topo. O primeiro item é o
  `BCES00510-AUTOSAVE`, que o jogo atualiza a cada checkpoint.
- **Carregar** mostra essa lista. O runtime não desenha o diálogo do sistema; vale o foco inicial pedido pelo jogo (o
  autosave). `PS3_SAVEDATA_ESCOLHA=<diretório, sufixo da data ou índice>` simula outra escolha nos testes.
- **Morrer e "Reiniciar a partir do último ponto de verificação"** volta ao checkpoint sem ler arquivo.
- **Salvar manualmente** é no ponto de save (R1), como no console: cria `BCES00510-AAMMDDhhmmss`.
- O log mostra a lista ordenada, o foco, o diretório carregado (`LOAD dir=`) e o atualizado (`SAVE dir=`).

**Cache:** o runtime guarda `/dev_hdd1` em `<jogo>\cache`. Um cache FIOS incompleto, deixado por uma execução
interrompida, faz o jogo reabrir `cache.idx` sem parar. Para começar limpo, tire essa pasta dali.

## 5. Atualizar

1. `git pull` no GOWPS3.
2. Se os patches mudaram, faça um checkout novo do ps3recomp numa pasta nova e aplique-os (2.1).
3. Se `gpu\` mudou, compile a ponte de novo (2.2).
4. `--passos projeto,compilar`. O build é incremental: só os `.cpp` que mudaram são recompilados.
5. Se mudou o tradutor SPU ou os módulos de job, repita a seção 2.7.

## 6. Variáveis úteis

### Execução

| Variável | Efeito |
|---|---|
| `PS3_RSX=live` | live draw D3D12 no lugar da ponte |
| `PS3_JANELA_FUNDO=1` | a janela não toma o foco; use em medidas |
| `GOW3_PPU_PRIO` | prioridade da thread principal do PPU (padrão: acima do normal) |
| `GOW3_WWS_EXEC=0` | desliga o executor Wws próprio |
| `GOW3_WWS_EXEC_STATS=<s>` | estatísticas do executor a cada s segundos |
| `PS3_SHADER_CACHE=<pasta>` | cache de shaders em disco, com pré-carga |

### Diagnóstico

Quatro diagnósticos baratos vêm ligados por padrão desde 17/11: `PS3_RSX_FIFO_DIAG=1`, `GOW3_FLAGWATCH=70038CEC`,
`SPU_FLAGGUARD=70038CEC` e `GOW3_STALL=20`. `GOW3_DIAG=0` desliga os quatro. Uma variável definida no ambiente ou no
`.env` prevalece sobre o padrão.

| Variável | O que mostra |
|---|---|
| `PS3_RSX_FIFO_DIAG=1` | no erro de FIFO: os últimos 64 cabeçalhos, os últimos 32 saltos do get e a memória na origem e no destino |
| `GOW3_STALL=<s>` | quando o jogo para: dump do SPURS, do flag e das listas |
| `SPU_FLAGGUARD=<ea>`, `GOW3_FLAGWATCH=<ea>` | escritas de SPU e do RSX numa palavra |
| `SPURS_FLAG_DBG=1` | cada mudança do workload flag |
| `SPURS_PM_TRACE=1` | cada execução de policy module |
| `SPU_SIG_TRACE_TS=<taskset>` | cada despertar de tarefa |
| `SPU_ATOM_EA=<ea>` | atômicos SPU numa linha |
| `GOW3_FIND=<valores>` | onde um u32 aparece na memória |
| `GOW3_DUMP=<ea:len>` | despejo de uma faixa de memória |
| `GOW3_PROF=<...>` | perfil por amostragem (use o exe e o `.map` do mesmo build) |

Como medir desempenho: [MEDICOES](../docs/MEDICOES.md).

## 7. Solução de problemas

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| `--passos compilar` termina em "PAROU" | o exe ainda está aberto | feche o exe e repita |
| Um patch não aplica | pasta do ps3recomp reaproveitada | checkout novo numa pasta nova (2.1) |
| O título vira BLES00000 e o jogo não passa da inicialização | libsre ausente | refaça 2.5 |
| O jogo reabre `cache.idx` sem parar | cache FIOS incompleto | tire a pasta `<jogo>\cache` |
| ~1–2 quadros por segundo | faltam os dados locais | rode 2.7 |
| Pouco desempenho rodando o exe direto | faltam as variáveis do `rodar` | use `--passos rodar` (2.9) |
| A imagem não muda depois de alterar `gpu\` | ponte velha | compile a ponte de novo (2.2) |
| O boot segue o caminho de "primeira vez" | sem save | copie o `BCES00510-USERDATA` (2.8) |

Nada do que é gerado (código traduzido, executável, logs com endereços do jogo) deve ir para o GitHub. A guarda
`native/tools/check_no_game_data.py` bloqueia.
```

---
---

# ARQUIVO 4 — `native/docs/ARQUITETURA.md` (novo)

```markdown
# Arquitetura do GOW3 nativo

Como o God of War III roda recompilado no PC. O estado atual está em [ESTADO_ATUAL.md](ESTADO_ATUAL.md).

## 1. Visão geral

    Cópia do jogo (EBOOT.BIN cifrado)
          │  RPCS3 do usuário: --decrypt (o projeto não contém chaves)
          ▼
    EBOOT.ELF (PowerPC 64, BCES00510 01.00, conferido por SHA-256)
          │
          ├─► tradução do PPU (ppu_lifter): 11.482 funções em C++
          ├─► tradução dos SPUs: programas embutidos, policy module "Wws_Job", 24 módulos de job
          ├─► libsre do firmware do usuário (só a LFQueue, por LLE)
          ▼
    runtime do ps3recomp + patches do projeto
          (HLE do firmware, SPURS, executor Wws, GCM, memória, ponte do RSX do RPCS3)
          ▼
    GOW3Native.exe (Windows x64)

## 2. PPU

- Cada função do EBOOT vira uma função C++. As chamadas ao firmware viram chamadas ao HLE do runtime.
- **Registradores em variáveis locais** nas funções mais usadas (lista feita por perfil), conferidas contra a versão
  original pela ferramenta `ppu_rl_diff`.
- **VMX:** operações de ponto flutuante em SSE e AVX2/FMA, bit a bit iguais às originais.
- **Memória:** endereços efetivos de 32 bits, como no PS3; `dcbz` coerente com os SPUs.

## 3. SPUs

### 3.1 Como o código SPU roda
- **Programas embutidos** (8, como o Edge Zlib) e o **policy module** "Wws_Job" são traduzidos antes.
- **Módulos de job** (24): traduzidos com **sementes**, os pontos de entrada vistos numa rodada do jogo. O que não foi
  traduzido roda no interpretador.
- **Módulos independentes de posição** (`--spu-pic`): copiados pelo job para endereços diferentes da memória local a
  cada vez; traduzidos com o endereço como parâmetro e reconhecidos pelo conteúdo.
- **Tradutor SPU:** registradores vivos, RZ (arredondamento como o SPU), recarga após chamadas, fusão de laços,
  entrada enxuta do desvio indireto.

### 3.2 SPURS e Wws
- O jogo usa duas instâncias SPURS ("Big" e "Little"). Cada lista de trabalho tem um identificador (**wid**).
- Listas citadas nos rastros: geometria **EDGE**, **RenderJobs**, **BatchJobList**, **ModelServerPrep** (serial) e
  BrBDblBufWrkld. [confirmar o wid de cada uma]
- **Contenção:** quantos SPUs uma lista pode usar ao mesmo tempo (`SPURS_MAXCONT_WID`).
- **Executor Wws próprio** (C) nas listas EDGE, no lugar do gerenciador traduzido.

### 3.3 EDGE
- A geometria do jogo, calculada nos SPUs.
- **Núcleos nativos** escritos à mão (skinning, normalização, iluminação, normais, índices) e o **caminho direto** do
  GOW3, conferidos byte a byte contra o job traduzido (modo sombra).

## 4. Sincronização com o RSX
- **FIFO:** os SPUs gravam comandos do RSX na memória. A cópia grava o salto-para-si do começo de cada linha por
  último, como garante o hardware do PS3.
- **Labels e relatórios** do RSX gravados dentro do lock de linha, para um PUTLLC da SPU não apagar o que o RSX
  gravou (flag do RsxSync).
- **MLAA:** as tarefas de antisserrilhado gravam em páginas protegidas pelo RSX; o DMA é permitido quando a página
  existe.

## 5. Gráficos
- **Ponte do RSX do RPCS3** (padrão desde 13/11), em `gpu/` do ps3recomp, vinda do ps3kit do Arnaldo Lima (GPL-2.0).
  Compilada com MSVC.
- **Live draw** (D3D12, `PS3_RSX=live`): o renderizador anterior, mantido como alternativa.
- **Cache de shaders** em disco (`PS3_SHADER_CACHE`), com pré-carga.

## 6. Firmware
- HLE do ps3recomp para quase tudo.
- **LLE seletivo da libsre:** só a LFQueue usa a libsre real do firmware do usuário, recompilada no PC dele.
- Vídeos: `cellVdec` com o FFmpeg.

## 7. Organização dos patches

| Patch | Conteúdo |
|---|---|
| `ps3recomp-gow3.patch` | runtime, SPURS, executor Wws, GCM, tradutores e ferramentas |
| `ps3recomp-gpu-1.patch` | `gpu/rsx` e `gpu/Emu` (RSX do RPCS3, GPL-2.0) |
| `ps3recomp-gpu-2.patch` | o resto de `gpu/` (ponte do ps3kit, GPL-2.0) |
| `ps3recomp-experimental-vperm-sse.patch` | experimental, fora do build |
| `ps3recomp-elfv1.patch` | só para o `ppu_diff` (já contido nos três primeiros) |

## 8. O caminho de um quadro

O quadro não é uma sequência fixa. Os rastros mostram listas que rodam ao mesmo tempo e esperas entre elas. O que
foi observado, com a data de cada rastro:

| Observação | Rastro |
|---|---|
| O PPU principal espera a conclusão de trabalho da `BatchJobList` antes de seguir com a lógica | 01/12 [confirmar] |
| As `RenderJobs` rodam nos primeiros ~10 ms do quadro, em dois SPUs (depois, até três) | 03/12 |
| A EDGE ocupa três SPUs até perto do fim do quadro | 03/12 |
| O fim da EDGE fica preso à cadeia da `ModelServerPrep` (~230 jobs, cada um dependente do anterior), e o PPU espera por ela | 03/12 |
| Antes de publicar a `ModelServerPrep`, o PPU esperava um lote da instância "Little" (resolvido com 2 SPUs nela) | 06/12 |
| Desacelerar a EDGE pesa mais no quadro; depois, a `ModelServerPrep`; as outras listas testadas pesam menos | 07/12, sensibilidade |
| No início do combate em Gaia, a thread principal do PPU limita o quadro | 11/12, sensibilidade |

Dependências demonstradas: os jobs da `ModelServerPrep` dependem do anterior (dividi-la deixou a imagem errada). As
demais relações vêm de rastros de cenas específicas e podem mudar com a cena e com as otimizações; acelerar um elo
costuma só mudar a espera de lugar.
```

---
---

# ARQUIVO 5 — `native/docs/MEDICOES.md` (novo)

```markdown
# Como medimos o desempenho e decidimos

Os números atuais estão em [ESTADO_ATUAL.md](ESTADO_ATUAL.md). Este documento descreve o método.

## 1. Regras

- Só contam **quadros reais**: um por flip do jogo.
- Diferenças entre protocolos nunca são apresentadas como ganho.
- O critério é fixado **antes** da série. Não se ampliam rodadas até aparecer significância.
- "Nenhuma diferença detectada" não prova igualdade nem ausência de regressão: diz só que a série não teve resolução
  para ver uma diferença menor que a menor diferença detectável.
- Ganhos medidos em datas diferentes não se somam: cada um vale sobre a base da sua época.

## 2. Protocolo atual (v1.4, desde 10/12/2026)

### Cenários
- **Horda de Gaia:** save congelado do combate com dezenas de mortos-vivos; roteiro com guarda, ataques e giro do
  analógico; rodada de 170 s.
- **Início de Gaia em God:** Novo Jogo, a fala do Kratos e a chegada dos inimigos; rodada de 200 s. A fala e os
  primeiros 30 s do combate também são relatados à parte.
- Os dois são alternados a cada par e **nunca comparados entre si**.
- Guardado como referência, fora das séries: o início de Gaia em Titan. Contra o God, deu +0,57 q/s (t 1,68): nenhuma
  diferença detectável nas condições testadas, o que não prova que pesem igual.

### Janela
Do início dos ataques até +120 s, sem descartar os primeiros segundos. Par inválido se alguma janela ficar abaixo de
118 s.

### Cache de shaders
Quente: cada rodada, dos dois lados, começa de uma cópia congelada (`cache_ref`, conferida por hash). O cache frio é
medido à parte, como "primeira partida". Os caches do driver e do Windows não são zerados; a alternância equilibra os
dois lados.

### Métricas
- **Média** = número de intervalos / soma dos intervalos.
- **1% low** = 1000 / média, em ms, do 1% de intervalos mais lentos (mais exigente que o "1000 / p99" de outros
  projetos).
- **p99**, **mediana**, **maior intervalo** e **quadros ≥ 50 ms**.
- Fonte: intervalos entre flips, pelo relógio de alta resolução (QPC).

### Série
- 16 pares em ordem ABBA.
- Ruído (A/A): menor diferença detectável ~0,98 q/s (horda) e ~0,85 q/s (Gaia/God).
- Cada rodada grava o ambiente (exe e hash, commits, save, variáveis); um par que difere além do comparado é recusado.

## 3. Outras ferramentas
- **Reprodução de jobs SPU** (`SPU_JOBCAP`, `SPU_JOBREPLAY`): exatidão de uma mudança no tradutor sem rodar o jogo.
- **Modo sombra:** a versão nova roda ao lado da original e compara; só vale com chamadas > 0.
- **A/B dentro da mesma execução** (ganchos EDGE): alternância em blocos de 3 s; promissor, sem decisão.
- **Sensibilidade:** desacelerar uma lista ou o PPU de propósito para ver o que segura o quadro.
- **us/job** das listas EDGE (`SPURS_PM_STATS`), com ruído de ±0,7 us/job por execução.

## 4. Histórico dos protocolos

| Período | Medida | Observação |
|---|---|---|
| até 11/11 | contador `[fps]` do live draw | **contava cada quadro duas vezes**. Só os valores tirados desse contador ficam ~2x maiores; eles estão marcados no HISTORICO. Não divida outros números |
| 11/11 a 08/12 | quadros reais (`[flip]`), luta da fase da época | só a média; a tabela de evolução desse período já está em quadros reais |
| 09 a 10/12 | v1.3: horda congelada, aquecimento de 10 s + 5 s sem shader | média de referência 38,97 (A/A) |
| desde 10/12 | v1.4 | dois cenários, janela inteira, cache quente |

## 5. Critérios de decisão

### Mudança individual
- Critério fixado antes da série. No item 5 de 10–11/12, por exemplo: t ≥ 2,5 nos dois cenários.
- Ganho num cenário só é **resultado específico**: registrado, sem ativar globalmente nem descartar sem analisar o
  outro.

### Pacote por acúmulo (autorização do Celso, 11/12/2026)
- Só entram mudanças **exatas**: testes sintéticos, capturas reais e modo sombra quando couber.
- Cada mudança pode ser retirada sozinha; o pacote fica num ramo experimental.
- O conjunto é medido num **único A/B** contra o padrão, nos dois cenários, com o critério fixado antes da série.
- Para entrar no padrão, o conjunto precisa:
  - **demonstrar benefício** (no pa1: t ≥ 2,5 em pelo menos um cenário);
  - **não mostrar regressão relevante** em nenhum dos dois: t ≤ −2,5, queda maior que a menor diferença detectável,
    caudas piores (1% low, p99, quadros ≥ 50 ms) ou falha de imagem, sombra, estabilidade ou saves.
- Não se exige ganho significativo nos dois cenários.
- Não se somam ganhos individuais: vale o conjunto.
- Inconclusivo: o pacote fica desligado e o trabalho segue para alvos maiores.

### Antes de entrar no padrão
Validação de inicializações em série, teste longo, saves e imagem (ver [VALIDACAO](VALIDACAO.md)).

## 6. Medidas invalidadas

| Medida | Motivo |
|---|---|
| Os valores tirados do contador `[fps]` antes de 11/11 | contagem dupla |
| "Ganho de 14%" sem os limites de float (07/11) | deixava a fase amarela (NaN): o trabalho mudava |
| "4:2 dá 32 q/s" | imagem errada (a `ModelServerPrep` tem dependência entre jobs) |
| Ganho em 7:4 pelo rastro de 4 s | os pares limpos deram −0,8 |
| +1,9 ms entre o início e o resto do combate (rastro de 10/12) | o "depois" caiu num trecho de vídeo |
| "Cache quente com mais quadros ≥ 50 ms" (horda, v1.3) | efeito da janela da v1.3; some na v1.4 |
```

---
---

# ARQUIVO 6 — `native/docs/VALIDACAO.md` (novo)

```markdown
# O que foi validado

O que foi testado, quanto e com qual versão. Um teste vale só para o que cobriu; "nenhuma falha vista" não prova que
a falha não existe.

| Área | Testado | Última versão conferida | Falta |
|---|---|---|---|
| Boot e abertura | inicializações em série a cada integração (30 a 51); 200 seguidas em 17/11 | [confirmar] | — |
| Vídeos | logo, abertura e cinemática dos deuses, com e sem `--pular-videos` | [confirmar] | os vídeos do resto da campanha |
| Menu | carregar, Novo Jogo, escolha de dificuldade | est10 | opções e extras |
| Início de Gaia | fala, chegada dos inimigos e 120 s de combate, em dezenas de rodadas | est10 | — |
| Horda de Gaia | 120 s de combate a partir do save congelado, em dezenas de rodadas | est10 | — |
| Execução longa | 1.200 s de execução sem travar: parte em combate; depois o Kratos morre e o teste segue na tela de morte [confirmar o tempo em combate] | [confirmar] | um teste longo só em combate, com controle por roteiro |
| Saves | carregar o autosave, salvar no ponto de save, continuar depois de morrer, reabrir | 18/11 [confirmar se foi refeito depois] | o diálogo de escolha de save |
| Controles | botões e analógico por roteiro (`PAD_FILE`) | 11/12 | jogo manual com controle real [confirmar] |
| Imagem | capturas a cada integração | est10 | comparação sistemática com o RPCS3; sombra de borda reta |
| Exatidão | sombra nos núcleos EDGE (milhões de chamadas, 0 diferenças), reprodução de jobs, testes diferenciais | est10 | — |
| Áudio | [confirmar] | | |
| Campanha | ver abaixo | — | ver abaixo |
| Instalação limpa | compila e joga; ~19 q/s com `sementes` e `executor` | 02/12 | refazer com a versão atual; uma máquina de terceiros |

## Campanha: o que foi verificado

- **Abertura e Gaia:** Novo Jogo até o combate do início de Gaia, pelo menu.
- **Horda de Gaia:** a partir de um autosave do RPCS3 (não por progressão contínua desde o início).
- **Tumba de Ares:** um save do RPCS3 carrega no altar "Tomb of Ares" e o Kratos chega à grade logo depois. A grade
  não abriu com o roteiro; frente suspensa em 11/12 (ver [ESTADO_ATUAL §8](ESTADO_ATUAL.md#8-frentes-suspensas)).
- **Não testado:** a progressão contínua do início do jogo até a Tumba de Ares, as transições entre essas áreas, e
  tudo depois da grade.
```

---
---

# ARQUIVO 7 — `native/docs/REPRODUTIBILIDADE.md` (substitui `PLANO_BUILDER.md`, com `git mv`)

```markdown
# Reprodutibilidade: o que é publicado, o que é gerado e o que falta

Objetivo: quem instala, partindo só deste repositório e da própria cópia do jogo, chega ao mesmo executável usado nas
medidas, sem receber nenhum dado do jogo.

## Onde estamos (11/12/2026)

- **Publicado:** ferramentas, código de integração, patches do ps3recomp, scripts do build.
- **Gerado no PC do usuário:** EBOOT.ELF, tradução, libsre, sementes, constantes do executor, especificações da fusão
  de laços, perfil do PGO.
- **Só no PC de desenvolvimento, sem gerador:** a especificação do `--spu-pic`, a lista de funções do PPU e os ganchos
  EDGE nativos.
- **Último teste de instalação limpa:** 02/12/2026, na máquina de desenvolvimento, protocolo de então: ~19 q/s reais
  com `sementes` e `executor`. Não é medição atual, não garante o resultado em outro PC e não se compara com os
  números da v1.4. Desde então entraram no padrão mudanças que dependem dos itens sem gerador.
  [confirmar: refazer o teste com a versão atual, nos dois cenários da v1.4]

## Implementado

| Artefato | Gerador | Desde | Resultado observado (data, base da época) |
|---|---|---|---|
| Sementes dos módulos de job | passo `sementes` | 02/12 | ~1,9 → ~18,6 q/s (02/12) |
| `wws_exec/gow3_wws_const.h` (executor) | passo `executor` | 02/12 | → ~19 q/s, 0 divergências (02/12) |
| Especificações da fusão de laços | passo `ciclos` | 02/12 | ~+0,6 q/s (02/12) |
| Perfil do runtime | `--runtime-pgo gerar` | 07/12 | ~+1,1 q/s (07/12) |
| Compilação incremental | o passo `projeto` troca só os `.cpp` alterados | 09/12 | um build de 5 min → 1 min 42 s (medido uma vez) |
| Rotação do log de compilação | a cada 200 MB | 09/12 | — |

## Parcial

| Artefato | O que existe | O que falta |
|---|---|---|
| Módulos de job (`--spu-jobs`) | saem de uma rodada (`wws_dump.py`) | um passo `jobs` que roda o roteiro e confere a cobertura |
| Rodada de perfil do PGO | o benchmark tem roteiro | ligá-lo ao `--runtime-pgo gerar` |

## Planejado

| Artefato | Plano | Ganho medido na época |
|---|---|---|
| Especificação do `--spu-pic` | passo `spupic`: achar no EBOOT do usuário os módulos SPU independentes de posição (assinatura da entrada + tamanho) e escrever a especificação | +2,2 a +3,1 q/s (04/12) |
| Lista de funções do PPU | passo `perfil-ppu`: rodada com amostragem; as N funções mais quentes que passam no `ppu_rl_diff` | ~+0,5 q/s (26/11, 58 funções) |
| Ganchos EDGE nativos | identificar o módulo pelo hash do conteúdo; achar a função por assinatura de instruções; ligar só com 0 diferenças numa rodada curta em modo sombra. Publicar os núcleos depende de decisão do Celso; até lá o builder funciona sem eles e avisa | +1,49 q/s só o skinning (08/12) |

Os ganhos acima não se somam e não valem igual sobre a base de hoje.

## Etapas do builder (planejado)

1. **Ferramentas:** VS/clang-cl, Python, ninja e Vulkan conferidos.
2. **Leitura:** EBOOT e PRX do disco do usuário, hashes conferidos contra a versão suportada.
3. **Sementes, executor, módulos:** precisam de uma rodada do jogo pelo roteiro.
4. **Projeto:** tradução.
5. **Compilação.**
6. **Perfil e ajustes opcionais:** PGO, lista do PPU, ganchos.
7. **Verificação:** rodada curta com capturas e sinais de vida e estado.

Progresso em JSON por linha (`{"etapa":..., "texto":..., "fracao":..., "restante_s":...}`) no stdout e o texto
legível no log; o tempo restante só depois de uma etapa medida; o `estado.json` guarda, por etapa, entradas (hashes),
saída e duração.

## Cancelamento seguro e retomada (planejado)

- Cada etapa escreve em `<saída>.novo` e troca no fim. Cancelar no meio deixa a versão anterior intacta e jogável.
  Hoje o build escreve direto em `build/`.
- Uma trava (`.gow3_build.lock` com o PID) impede dois builds na mesma pasta e é liberada se o processo morreu.
- Ctrl+C ou "parar" encerram o ninja e as rodadas do jogo pela árvore de processos (lição de 09/12: parar só o
  processo pai deixou o laço e o jogo rodando).
- Uma etapa é pulada quando os hashes das entradas batem com os do `estado.json`.
- Uma falha descarta o que a causou, para a próxima tentativa não repetir o mesmo erro.

## Validação das entradas e ferramentas (planejado)

- Disco do jogo: versão (BCES00510) e hash dos executáveis; outra versão → mensagem clara, sem tentar.
- Compilador: o clang-cl tem que casar com a STL do Visual Studio (o CI quebrou em 12/2026 com a STL do VS 18 e o
  clang 20 avulso). Usar o clang-cl do próprio VS e compilar um `<vector>` de teste antes.
- Espaço em disco estimado por etapa antes de começar.

## Aviso de driver (planejado)

- Fundamentado: a ponte do RSX registra a versão do driver e a GPU. Uma falha na criação do dispositivo Vulkan, ou uma
  queda conhecida, vira aviso com a versão observada e o que fazer.
- Um driver só vai para a lista "incompatível" com uma falha reproduzida e registrada.

## Pacote de logs (planejado)

- Pasta `relatorio_<data>/` com: os logs do build e da última rodada (o começo e os últimos MB), `estado.json`, versão
  do repositório e dos patches, GPU, driver e Windows, e as variáveis `PS3_*`, `SPU_*` e `GOW3_*` usadas.
- Censura: caminhos do usuário viram `<jogo>`, `<trabalho>` e `<home>`; o nome do usuário e o e-mail saem.
- Nunca entram: saves, EBOOT, PRX, memória, código traduzido ou endereços do jogo.
- Nada é enviado: o usuário anexa se quiser.

## Menos cópias de dados (planejado)

- Objetos por conteúdo, num repositório único com hard links; exes de teste guardados por hash; os dados do jogo lidos
  no lugar quando possível.

## Instalação fora do ambiente de desenvolvimento (planejado)

- Pacote final: o exe, as DLLs da ponte, a licença e um manifesto SHA-256 (para verificar e reparar), com a pasta de
  saves do usuário fora do que o builder toca.
- Os padrões que hoje só o `rodar` aplica passam a valer no executável, sem variáveis de ambiente.
- O roteiro de medida fica como ferramenta à parte.
```

---
---

# ARQUIVO 8 — `native/game/HISTORICO.md` (topo novo e método)

```markdown
# Histórico do GOW3 nativo

O diário do projeto: decisões, medidas, experimentos descartados e o porquê. O estado atual está em
[ESTADO_ATUAL](../docs/ESTADO_ATUAL.md); a instalação, no [LEIA-ME](LEIA-ME.md).

As entradas estão em ordem cronológica dentro de cada mês, com o texto original. Cada número segue a medida da sua
época ([MEDICOES §4](../docs/MEDICOES.md#4-histórico-dos-protocolos)). Os valores tirados do contador `[fps]` do live
draw, até 11/11, contam cada quadro duas vezes e estão marcados com **[contador duplo]**; os demais não devem ser
divididos.

## Índice

### Outubro de 2026
- 28/10 — o jogo inteiro traduzido e compilado; primeira execução
- 29/10 — primeira imagem, abertura, menu e a primeira fase
- 30/10 — perfil da fase com imagem
- Compilar sobre o ps3kit (ramo `gow3`)

### Novembro de 2026
- 02/11 e 03/11 — trabalho autônomo; envio semanal
- 05/11 — ideias do Arnaldo e primeiros núcleos EDGE nativos
- 11/11 — código do Arnaldo, gravação e reprodução de jobs, ponte do RSX, correção da métrica
- 12/11 — ascension-native aplicado à EDGE; executor Wws próprio
- 13/11 — geração de código SPU
- 15/11 — pacote fundido
- 17/11 — integração validada; fila nova
- 18/11 — desync da FIFO; saves reais; instalação limpa; missão 60 q/s
- 21/11 a 26/11 — caminho direto, listas EDGE em 3 SPUs, registradores do PPU

### Dezembro de 2026
- 01/12 — mapa do caminho crítico; fusão de laços
- 02/12 — instalação limpa gera os dados locais; MLAA; RenderJobs e BatchJobList em 2 SPUs
- 03/12 — VMX rápido; sementes das falhas de despacho; entrada enxuta do desvio
- 04/12 — ganchos EDGE; módulo independente de posição da BatchJobList
- 06/12 — instância "Little" com 2 SPUs; VMX em SSE
- 07/12 — float do SPU pelo host; PGO do runtime
- 08/12 — skinning EDGE mais rápido
- 09/12 — série ak3 fora de ordem e a reserva da tarefa; protocolo v1.3
- 10/12 — protocolo v1.4; cenário do início de Gaia; cache frio × quente; Titan; janela de 60 s
- 11/12 — sk3 e pacote sem ganho; trecho pesado do início do combate; vperm; decisões do Celso; Tumba suspensa às 17h58

### Instruções antigas
- Guia de instalação de outubro de 2026, mantido como registro (não vale mais)
```

**Método da reorganização (para a IA local, não vai no arquivo):**
1. Guardar uma cópia do HISTORICO original.
2. Mover as entradas, sem mudar o texto, para o mês certo e em ordem cronológica. As instruções antigas (o começo e o
   fim do arquivo atual) vão para "Instruções antigas".
3. Marcar com **[contador duplo]** só os valores que vieram do `[fps]` do live draw antes de 11/11.
4. **Provar por conteúdo que nada se perdeu:** normalizar os dois textos (espaços, quebras de linha), dividir em
   parágrafos e conferir que todo parágrafo do original aparece no novo. Registrar no commit o número de parágrafos
   do original, quantos foram achados no novo e a lista dos que mudaram de propósito, com o motivo.

---
---

# ARQUIVO 9 — `native/docs/ORIGEM_COMPONENTES.md` (seção de licenças)

Substitui a seção "Licença do resultado"; o resto do arquivo continua igual. **Cada linha da tabela "Do código-fonte"
precisa ser conferida no commit de origem antes de publicar.**

```markdown
## Licenças

### Do código-fonte

Conferidas no commit de origem em [confirmar a data].

| Código | Licença | Onde foi conferida |
|---|---|---|
| GOWPS3 (este repositório) | **GPL-2.0-only** | `LICENSE` da raiz |
| ps3recomp | MIT | [confirmar: `LICENSE` em 4e8f3ca8] |
| `gpu/rsx` e `gpu/Emu` (RSX do RPCS3) | GPL-2.0 | [confirmar: RPCS3 1b336f41f] |
| O resto de `gpu/` (ponte do ps3kit) | GPL-2.0 | [confirmar: `gpu/README.md` do ps3kit 2e972569] |
| ps3kit fora de `gpu/` | [confirmar no commit 2e972569] | |
| gow-ascension-pc | [confirmar no commit de origem] | |
| ascension-native | [confirmar no commit 8157f09; o inventário atual registra "sem arquivo de licença; uso autorizado pelo Arnaldo em 12/11"] | |

### Do executável

- O que define a obrigação é o que está **ligado** ao executável. O `GOW3Native.exe` liga a ponte (`gpu/`) e, por
  isso, é distribuído sob GPL-2.0, qualquer que seja o renderizador escolhido ao rodar (`PS3_RSX=live` muda só o que
  é usado, não o que está ligado).
- Um executável compilado sem a ponte não ligaria o código do RPCS3; mesmo assim, contém o código do GOWPS3,
  GPL-2.0-only.
```

---
---

# ARQUIVO 10 — `native/docs/IDEIAS_LONGSHOT.md` (seção nova no fim)

```markdown
## Resultado do que foi experimentado (atualizado em 11/12/2026)

O estudo acima é de 09/12/2026 e fica como estava, com as estimativas da época. O que aconteceu com cada ideia:

| Ideia | Resultado |
|---|---|
| Aquecimento por evento de shader e recusa por ambiente | Feitos na v1.3 (09/12). A recusa por ambiente continua; o aquecimento foi substituído na v1.4 (10/12) pela janela sem descarte e pelo cache de shaders quente |
| Quadros ≥ 50 ms e 1% low | Feitos (09/12) |
| Relógio de alta resolução por quadro | Feito: o relógio antigo andava em degraus de ~15,6 ms |
| A/B dentro da mesma execução (ganchos EDGE) | Feito. A/A interno +0,1%; A/B +2,8%, inconclusivo. A eficiência (~40 min contra ~2 h) é projeção, não confirmada |
| Cenas reproduzíveis | Feitas: horda e início de Gaia. A janela de 60 s foi testada e reprovada |
| Geração incremental | Feita: um build de 5 min caiu para 1 min 42 s (medido uma vez) |
| Builder, progresso, cancelamento, pacote de logs | No papel, em [REPRODUTIBILIDADE.md](REPRODUTIBILIDADE.md) |
```

---
---

# ARQUIVO 11 — `native/README.md`

```markdown
# native: a recompilação nativa do God of War III

Tudo da recompilação estática do God of War III (PS3, BCES00510) para Windows x64, sobre o
[ps3recomp](https://github.com/sp00nznet/ps3recomp). A visão geral está no [README principal](../README.md).

## Ordem de leitura

1. [README principal](../README.md): o que é o projeto.
2. [docs/ESTADO_ATUAL.md](docs/ESTADO_ATUAL.md): onde estamos.
3. [game/LEIA-ME.md](game/LEIA-ME.md): instalar e rodar.
4. [docs/REPRODUTIBILIDADE.md](docs/REPRODUTIBILIDADE.md): o que uma instalação nova alcança.
5. [docs/ARQUITETURA.md](docs/ARQUITETURA.md): como funciona.
6. [docs/MEDICOES.md](docs/MEDICOES.md) e [docs/VALIDACAO.md](docs/VALIDACAO.md): como medimos e o que foi testado.
7. [game/HISTORICO.md](game/HISTORICO.md): o diário.
8. [docs/ORIGEM_COMPONENTES.md](docs/ORIGEM_COMPONENTES.md): código de terceiros e licenças.

## Conteúdo

| Pasta ou arquivo | O que é |
|---|---|
| [`game/`](game/) | `gow3_build.py` (traduz, monta, compila, gera dados locais e roda), integração com o runtime, executor Wws, ponte do RSX, LLE da libsre e diagnósticos |
| [`analyzer/`](analyzer/) | GOW3_Native_Analyzer: identifica o EBOOT, gera o EBOOT.ELF pelo RPCS3 do usuário e compara funções traduzidas com o PowerPC original |
| [`ppu_diff/`](ppu_diff/) | corpus sintético PowerPC, comparado com o QEMU (97/97 casos idênticos) |
| [`tools/`](tools/) | ferramentas de análise e preparação, e a guarda contra dados do jogo |
| [`docs/`](docs/) | estado, arquitetura, medições, validação, reprodutibilidade, origem dos componentes e estudos datados (auditoria do ps3recomp, ecossistema, ps3kit, Longshot), que conservam as medidas da época |
| `PS3RECOMP_COMMIT.txt` | commit fixado do ps3recomp (v0.18.0, `4e8f3ca8`) |
| `ps3recomp-*.patch` | as mudanças sobre o ps3recomp (ver [ARQUITETURA §7](docs/ARQUITETURA.md#7-organização-dos-patches)) |

## Regras

- Nenhum arquivo do jogo, firmware, chave ou código gerado a partir do jogo entra no repositório. A guarda
  `tools/check_no_game_data.py` roda em todo envio.
- O EBOOT cifrado é convertido pelo RPCS3 do próprio usuário. O projeto não contém chaves.
- Compilar não é funcionar: cada mudança é conferida antes de entrar no padrão.
```

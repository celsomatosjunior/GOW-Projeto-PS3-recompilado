# native: a recompilação nativa do God of War III

Esta pasta contém todo o trabalho de recompilação estática do God of War III (PS3, BCES00510) para
Windows x64, sobre o [ps3recomp](https://github.com/sp00nznet/ps3recomp). A visão geral, o estado atual
e os créditos estão no [README principal](README_GOWPS3_native-recomp.md).

## Conteúdo

| Pasta ou arquivo | O que é | Documentação |
|---|---|---|
| [`game/`](https://github.com/celsomatosjunior/GOWPS3/blob/3c5e212/native/game) | O jogo inteiro: `gow3_build.py` (traduz, monta, compila e roda), integração do GOW3 com o runtime, executor Wws (`gow3_wws_exec.c`), ponte do RSX (`gow3_rsx_rpcs3.cpp`), LLE seletivo da libsre e diagnósticos | [LEIA-ME](LEIA-ME_JOGO_NATIVO.md) (instalação e uso) e [HISTORICO](../historico/HISTORICO.md) |
| [`analyzer/`](https://github.com/celsomatosjunior/GOWPS3/blob/3c5e212/native/analyzer) | GOW3_Native_Analyzer: identifica o EBOOT, gera o EBOOT.ELF pelo RPCS3 do usuário, analisa o código e compara funções traduzidas com o PowerPC original, com estados sintéticos e reais | [README](https://github.com/celsomatosjunior/GOWPS3/blob/3c5e212/native/analyzer/README.md) |
| [`ppu_diff/`](https://github.com/celsomatosjunior/GOWPS3/blob/3c5e212/native/ppu_diff) | Corpus sintético em C compilado para PowerPC, rodado no QEMU e comparado com a tradução do ps3recomp (97/97 casos idênticos) | — |
| [`tools/`](https://github.com/celsomatosjunior/GOWPS3/blob/3c5e212/native/tools) | Ferramentas de análise e preparação (imports, PRX, mapas, patches do RPCS3, sementes dos jobs, sondas pelo GDB do RPCS3) e a guarda contra dados do jogo | — |
| [`docs/`](https://github.com/celsomatosjunior/GOWPS3/blob/3c5e212/native/docs) | [Estado atual](ESTADO_ATUAL.md), [arquitetura](../tecnico/ARQUITETURA.md), [medições](../medicao/MEDICOES.md), [validação](../medicao/VALIDACAO.md), [relatório de 24 a 29/12](../relatorios/RELATORIO_2026-12-29.md), [relatório consolidado](../relatorios/RELATORIO_CONSOLIDADO_2026-12-29.md), [reprodutibilidade](../tecnico/REPRODUTIBILIDADE.md), [origem dos componentes](../tecnico/ORIGEM_COMPONENTES.md) e estudos datados, que conservam as medidas da época: [auditoria do ps3recomp](../tecnico/AUDITORIA_PS3RECOMP.md), [pesquisa do ecossistema](../pesquisa/PESQUISA_ECOSSISTEMA.md), [comparação com o ps3kit](../tecnico/PS3KIT_COMPARACAO.md), [ideias do Longshot](../pesquisa/IDEIAS_LONGSHOT.md) | — |
| `PS3RECOMP_COMMIT.txt` | Commit fixado do ps3recomp (v0.18.0, `4e8f3ca8`) | — |
| `ps3recomp-gow3.patch` | Runtime, SPURS, executor Wws, GCM, tradutores e ferramentas | [LEIA-ME](LEIA-ME_JOGO_NATIVO.md) |
| `ps3recomp-gpu-1.patch`, `ps3recomp-gpu-2.patch` | A ponte do RSX do RPCS3 (GPL-2.0): `gpu/rsx`, `gpu/Emu` e o resto de `gpu/` | [ORIGEM_COMPONENTES](../tecnico/ORIGEM_COMPONENTES.md) |
| `ps3recomp-experimental-vperm-sse.patch` | Experimental, **não** aplicado no build: `vperm` do VMX por PSHUFB (aplicar por cima dos três patches acima). Mesmos bytes em 4 milhões de casos de teste, mas sem ganho medido no jogo em 11/12; guardado para referência | [HISTORICO](../historico/HISTORICO.md) |
| `ps3recomp-experimental-c3a-sticky.patch` | Experimental, **não** aplicado no build (chave `PS3_SPURS_STICKY_SEM_AVISO`, desligada): o re-run do sticky do SPURS que não grava solta o lock sem aviso. Reduziu o custo do lock (999→174 ciclos por posse no ponto), mas o A/B de 60 pares de 25/12 deu inconclusivo; guardado para referência | [ESTADO_ATUAL](ESTADO_ATUAL.md) |
| `ps3recomp-experimental-c3-faixas.patch` | Experimental, **não** aplicado no build (chave `PS3_SPU_LL_FAIXAS`, desligada): o lock de linha global vira 256 faixas por linha de 128 B, com ordem única de aquisição e invalidação por geração. Testes em [`tests/c3_faixas`](https://github.com/celsomatosjunior/GOWPS3/blob/3c5e212/native/tests/c3_faixas); não aprovado no A/B oficial de 26/12 e suspenso por uma trava da GPU | [ESTADO_ATUAL](ESTADO_ATUAL.md) |
| `ps3recomp-elfv1.patch` | `--toc` explícito para ELF. Já está contido nos três patches acima; só serve ao `ppu_diff` | — |

## Ordem de leitura

1. [README principal](README_GOWPS3_native-recomp.md): o que é o projeto.
2. [docs/ESTADO_ATUAL.md](ESTADO_ATUAL.md): onde estamos.
3. [game/LEIA-ME.md](LEIA-ME_JOGO_NATIVO.md): instalar e rodar.
4. [docs/ARQUITETURA.md](../tecnico/ARQUITETURA.md): como funciona.
5. [docs/MEDICOES.md](../medicao/MEDICOES.md): como medimos e decidimos.
6. [docs/VALIDACAO.md](../medicao/VALIDACAO.md): o que foi testado e o que falta.
7. [docs/REPRODUTIBILIDADE.md](../tecnico/REPRODUTIBILIDADE.md): o que uma instalação nova alcança.
8. [game/HISTORICO.md](../historico/HISTORICO.md): o diário.
9. [docs/ORIGEM_COMPONENTES.md](../tecnico/ORIGEM_COMPONENTES.md): código de terceiros e licenças.

## Regras

- Nenhum arquivo do jogo, firmware, chave ou código gerado a partir do jogo entra no repositório.
  A guarda `tools/check_no_game_data.py` (workflow `guard.yml`) roda em todo envio.
- O EBOOT cifrado é convertido pelo RPCS3 do próprio usuário. O projeto não decifra SELF de varejo e
  não contém chaves.
- O RPCS3 é referência de comportamento e, pela ponte, o renderizador. O código do jogo roda
  recompilado.
- Compilar não é funcionar: cada mudança é conferida (reprodução de jobs, modo de conferência, A/B no
  jogo) antes de entrar no padrão.

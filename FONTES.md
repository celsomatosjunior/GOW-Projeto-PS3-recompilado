# Fontes deste espelho

Montado em 31/12/2026. Os documentos copiados foram mantidos com o conteúdo original; só os links relativos foram ajustados
para a nova estrutura (os que apontavam para código ou arquivos não copiados foram removidos, porque o repositório de desenvolvimento é privado).

| Origem | Commit | O que foi copiado | Para onde |
|---|---|---|---|
| GOWPS3, ramo `native-recomp` | `3c5e212` (29/12/2026) | `README.md`, `CREDITS.md`, `THIRD_PARTY.md`, `LICENSE`, `native/README.md`, `native/game/LEIA-ME.md`, `native/game/HISTORICO.md`, `native/docs/*.md` (exceto `PLANO_BUILDER.md`, que só redireciona) | `docs/estado/`, `docs/tecnico/`, `docs/medicao/`, `docs/historico/`, `docs/relatorios/`, `docs/pesquisa/`, raiz |
| GOWPS3, ramo `main` | `59958d0` (29/12/2026) | `README.md`, `docs/AUDITORIA.md`, `docs/COMPILACAO.md`, `docs/GOW3_PS3_PC.md`, `docs/RELATORIO_COMPILACAO_TESTES.md` | `docs/launcher-rpcs3/` |
| Projeto "God of War" (documentos da nuvem) | — | pesquisa externa (inventário, pacote, conferência local), ordem do beta inicial | `docs/pesquisa/`, `docs/missoes/` |
| Relatórios e ordens trocados durante o trabalho | — | relatório de 15 dias (17/11), relatórios de 09–10/12 e 11/12, resumo de 11/12, histórico inicial, tabela de estabilidade (29/12), missões originais, correções e proposta da documentação (11/12) | `docs/relatorios/`, `docs/historico/`, `docs/estabilidade/`, `docs/missoes/`, `docs/documentacao-revisoes/` |
| Escrito para este espelho | — | `README.md`, `docs/decisoes/DECISOES_E_ORDENS.md`, `docs/decisoes/ORDENS_PRINCIPAIS.md`, `docs/medicao/PROTOCOLO_VIGENTE.md`, este arquivo | — |

## O que ficou de fora, de propósito

- Todo código-fonte, scripts, patches, arquivos de build, testes e ferramentas (estão no repositório privado de desenvolvimento).
- Saídas do analisador e listas de funções (derivadas do jogo), resultados brutos de testes, logs e capturas.
- Arquivos do jogo, firmware, chaves, saves, executáveis e qualquer dado derivado do jogo.
- Transcrições brutas das conversas com a IA local: o conteúdo relevante está resumido em
  [DECISOES_E_ORDENS](docs/decisoes/DECISOES_E_ORDENS.md) e nos relatórios.

## Documentos datados

Relatórios, missões e revisões descrevem o estado **na data indicada** e podem conter afirmações corrigidas depois (por
exemplo, a classificação da GPU sem resposta como "nova, só no C3", corrigida em 29/12). O estado vigente está no
[README](README.md), no [ESTADO_ATUAL](docs/estado/ESTADO_ATUAL.md) e no [protocolo vigente](docs/medicao/PROTOCOLO_VIGENTE.md).

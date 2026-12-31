# God of War III (PS3) recompilado para PC — memória do projeto

Projeto independente de fã, idealizado e conduzido pelo **Dr. Celso Matos Junior**, com desenvolvimento auxiliado por
inteligência artificial (uma IA local que executa o trabalho no PC de medição e uma IA na nuvem que revisa, escreve as
ordens e pesquisa) e com contribuições da comunidade.

Este repositório é o **espelho organizado da documentação**: estado, decisões, ordens, protocolos de medição,
resultados, estabilidade, pesquisa e histórico, de 15/10/2026 até 31/12/2026. **Não contém código-fonte, executáveis,
patches nem scripts.** O código está em:

| Repositório | Conteúdo |
|---|---|
| [GOWPS3, ramo `native-recomp`](https://github.com/celsomatosjunior/GOWPS3/tree/native-recomp) | recompilação nativa (PPU, SPU, runtime, ponte RSX, builder) |
| [GOWPS3, ramo `main`](https://github.com/celsomatosjunior/GOWPS3) | launcher antigo sobre o RPCS3 e README espelhado |
| Repositório compartilhado (privado) | cópia do `native-recomp` para colaboração |

> **Nenhum arquivo do jogo, firmware, chave, save ou dado derivado do jogo está aqui.** Cada pessoa usa a própria
> cópia legal do jogo (BCES00510, versão 01.00).

---

## Onde estamos (31/12/2026)

| | Situação |
|---|---|
| Código do PPU | todo traduzido (11.482 funções); o jogo roda nativo no Windows |
| O que funciona | abertura, vídeos, menu, combate e saves nas áreas testadas |
| Velocidade de referência | **39,53 q/s** (horda de Gaia) e **39,89 q/s** (início de Gaia), A/B de 23/12, protocolo v1.4, Ryzen 9 5950X + RX 9070 XT |
| Marcos | 30 q/s alcançado em 04/12; 45 e 60 em aberto. Meta da 1.0: 60 q/s reais, sem geração de quadros |
| Último ganho integrado | envio à GPU a cada 250 desenhos (23/12) |
| Marco pessoal | pré-beta congelado em 28/12 (uso pessoal do Celso) |
| Em andamento | validação da janela curta (benchmark v1.5), medição da EDGE em 4 SPUs, beta pessoal portátil (ordem de 30/12, Etapa A) |
| Problemas abertos | GPU sem resposta (origem não determinada), trava rara na abertura (0x51, 0→1), defeito no encerramento, campanha depois da Tumba de Ares não testada |

Detalhes: [estado atual](docs/estado/ESTADO_ATUAL.md) · [relatório consolidado](docs/relatorios/RELATORIO_CONSOLIDADO_2026-12-29.md) ·
[estabilidade](docs/estabilidade/TABELA_ESTABILIDADE_2026-12-29.md).

Números de datas ou protocolos diferentes **não se somam nem se comparam diretamente** (o contador anterior a 11/11
contava cada quadro duas vezes; a janela e os cenários mudaram em 10/12).

---

## Linha do tempo resumida

| Período | O que aconteceu |
|---|---|
| 15–26/10 | launcher em C++ sobre o RPCS3; auditoria do ps3recomp; analisador; pesquisa do ecossistema |
| 28–29/10 | primeira execução nativa no PC; primeira imagem, menu, Novo Jogo e fase do Poseidon |
| 03–16/11 | módulos de job SPU traduzidos; núcleos EDGE nativos; contador de quadros corrigido (11/11); ponte com o RSX do RPCS3 (adaptada do trabalho de Arnaldo Lima) |
| 17–30/11 | desync da FIFO e falta do RSX dentro do lock corrigidos; listas EDGE em até 3 SPUs; ~19–20 q/s reais |
| 01–08/12 | MLAA liberado, AVX2/FMA no PPU, módulo SPU interpretado traduzido, segunda instância SPURS, PGO do runtime: **~31 q/s (04/12)** e ~35,7 (08/12) |
| 09–11/12 | reserva com supervisor; protocolo v1.3 e **v1.4**; documentação reescrita |
| 15/12 | chat único; frente "onde vai o tempo"; trava global de linha medida |
| 17/12 | **E4**: executor nativo do ModelServerPrep (wid 4) integrado, ~39,2 q/s |
| 22–23/12 | diagnóstico por quadro lento; **envio a cada 250 desenhos** integrado (~39,5–39,9 q/s); correção da trava 1→2 do label 0x51 |
| 24–27/12 | C2, C3a e C3 medidos e não aprovados; revisão do critério de decisão; pesquisa externa (nuvem) e conferência local |
| 28/12 | marco pré-beta pessoal; benchmark v1.5 candidato; operação contínua com o PC em uso |
| 29/12 | sensibilidade da v1.5; GPU sem resposta reclassificada (já existia antes do C3); tabela de estabilidade; relatório consolidado |
| 30/12 | ordem do beta pessoal portátil (Etapa A) |

Linha do tempo completa: [relatório consolidado, seção 2](docs/relatorios/RELATORIO_CONSOLIDADO_2026-12-29.md) e
[HISTORICO](docs/historico/HISTORICO.md).

---

## Mapa deste repositório

| Pasta | O que tem |
|---|---|
| [`docs/estado/`](docs/estado/) | estado atual, LEIA-ME do jogo nativo (receitas de build), READMEs do GOWPS3 |
| [`docs/decisoes/`](docs/decisoes/) | **todas as decisões e ordens do Celso em sequência**, e o texto das ordens principais |
| [`docs/medicao/`](docs/medicao/) | **protocolo vigente**, medições, validação |
| [`docs/relatorios/`](docs/relatorios/) | relatórios datados (15 dias, 09–10/12, 11/12, 24–29/12, consolidado) |
| [`docs/estabilidade/`](docs/estabilidade/) | famílias de travada, GPU sem resposta, exposição e taxas |
| [`docs/tecnico/`](docs/tecnico/) | arquitetura, reprodutibilidade, origem dos componentes e licenças, auditorias |
| [`docs/pesquisa/`](docs/pesquisa/) | ecossistema de recompilação, ideias do Longshot, pacote da pesquisa externa e conferência local |
| [`docs/historico/`](docs/historico/) | HISTORICO completo (por mês) e o histórico inicial do projeto |
| [`docs/missoes/`](docs/missoes/) | as missões originais e as ordens de missão (investigação externa, beta inicial) |
| [`docs/documentacao-revisoes/`](docs/documentacao-revisoes/) | as correções e a proposta que reescreveram a documentação em 11/12 |
| [`docs/launcher-rpcs3/`](docs/launcher-rpcs3/) | documentação do launcher antigo sobre o RPCS3 (ramo `main`) |
| [`FONTES.md`](FONTES.md) | de onde veio cada documento (repositório, ramo e commit) |

Por onde começar: este README → [decisões e ordens](docs/decisoes/DECISOES_E_ORDENS.md) →
[protocolo vigente](docs/medicao/PROTOCOLO_VIGENTE.md) → [estado atual](docs/estado/ESTADO_ATUAL.md).

---

## Regras permanentes do projeto

- Nenhum arquivo comercial, código proprietário, executável do jogo, chave ou firmware nos repositórios. Todo envio passa
  pela guarda `check_no_game_data.py`.
- Não implementar contorno de DRM: o EBOOT é convertido pelo RPCS3 do próprio usuário.
- Não copiar componentes de terceiros sem conferir a licença. O GOWPS3 é **GPL-2.0-only**: código GPL-3.0 só inspira, nunca
  é incorporado.
- Nunca confundir compilação com execução funcional. Não inventar resultados, benchmarks ou testes.
- Commits em nome do Celso; envio semanal às terças, aos dois repositórios, sem force push.
- A IA local trabalha continuamente, em segundo plano, com reserva oficial, uma tarefa pesada por vez e teto de 97% do uso
  semanal. A PAUSA é exclusiva do Celso.

---

## Créditos e licença

Créditos completos em [CREDITS.md](CREDITS.md) e [THIRD_PARTY.md](THIRD_PARTY.md); origem e licença de cada componente em
[ORIGEM_COMPONENTES](docs/tecnico/ORIGEM_COMPONENTES.md). A base de recompilação é o
[ps3recomp](https://github.com/sp00nznet/ps3recomp) (MIT); o renderizador é o RSX do [RPCS3](https://github.com/RPCS3/rpcs3)
(GPL-2.0), integrado por uma ponte adaptada do trabalho de Arnaldo Lima.

Documentação distribuída sob a mesma licença do projeto, [GPL-2.0-only](LICENSE).

God of War é marca da Sony Interactive Entertainment. Este é um projeto de fã, sem vínculo com a Sony ou a Santa Monica
Studio.

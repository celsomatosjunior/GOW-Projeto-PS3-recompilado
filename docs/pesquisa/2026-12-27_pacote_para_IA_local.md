# GOW3 nativo: pacote de passagem da investigação de recompilação

**Data:** 27/12/2026. **Executado por:** sessão na nuvem, parte A da missão. **Destino:** IA local, parte B.

**Base comparada:** GOWPS3 `native-recomp` `6441c7882f5892b1203a22b21d20d09ce3cb776a` (26/12/2026), com `ps3recomp-gow3.patch` aplicado sobre o ps3recomp `4e8f3ca87a3e1d87bb83b8b7e9348fe2685cd514` numa cópia isolada. As linhas citadas como "GOW3" são dessa árvore já com o patch.

**Limites:** só leitura. Nada foi compilado, executado ou medido. O GOWPS3 não foi alterado. O runtime local (`integra-17nov`, `roteiro`) pode ter mudado depois do patch publicado.

**Rótulos:** [código] = lido no código. [publicado] = resultado declarado pelos autores, no jogo e na máquina deles. [inferência] = deduzido. [hipótese] = precisa de medida.

---

## 1. Resumo executivo

1. A fonte mais útil foi o port de *Demon's Souls* e o fork do ps3recomp que ele usa. É a mesma base do GOW3, com licença MIT e um registro honesto do que deu e do que não deu ganho.
2. **O1 (P0): caminho enxuto de DMA das SPUs.** No GOW3, todo DMA que passa por `mfc_submit` e `mfc_do_transfer` atravessa sondas de diagnóstico desligadas. O port tem um caminho que as pula de uma vez. **Atenção:** a condição original exclui `policy_mode`, e os jobs da EDGE rodam com `policy_mode = 1`. Copiado como está, não teria efeito na EDGE.
3. **O2 a O4 (P1):** acordar só a SPU que recebeu trabalho; dividir o envio à GPU no fim do passe; marcar de uma vez as páginas confirmadas por `VirtualQuery`.
4. **O C3 (faixas do lock de linha) não ganhou argumento novo.** O port usa lock em faixas e testou ir além, tirando o lock da gravação coerente do PPU: +0,4%, dentro do ruído [publicado]. Isso concorda com os resultados neutros do GOW3 e não fornece a hipótese causal que falta para retomá-lo.
5. Nenhuma oportunidade tem ganho comprovado no GOW3. O próprio port avisa que cortes abaixo de 1% de uma thread somem nas esperas das outras.

### Ordem sugerida

| Ordem | Item | Por que primeiro |
|---|---|---|
| 1 | Contadores de O1, O2 e O4 | Leves, mas exigem build e rodada: **esperar o fim da validação em andamento**. Decidem se vale implementar |
| 2 | O1 | Ataca o runtime das SPUs, 28% das amostras da EDGE e 34% das da wid 4 (15/12) |
| 3 | O3 | Mesmo executável com chave; continua uma mudança já aprovada (`PS3_RSX_SUBMIT_DRAWS`) |
| 4 | O2 e O4 | Dependem do que os contadores mostrarem |

---

## 2. Oportunidades P0 e P1

### O1. Caminho enxuto de DMA (P0)

| Campo | Conteúdo |
|---|---|
| Categoria | Redução de overhead; FPS reais; adaptação intermediária |
| Origem | https://github.com/JonathanDC64/ps3recomp, ramo padrão, lido em `892f8ddd6c3be82d2e1f6e520a9808b7426fb29d` |
| Commits | `131e636b5648abd6ed631bfd69c1c357485330ec` (cria o caminho), `46e46ec1bbf913d54d14d82f7d51941bfe9a1336` (barateia), `34f88565afb7652d7c13f338b03b846b9286e440` (listas) |
| Arquivo e funções | `runtime/spu/spu_dma.h`: `mfc_diag` (1198), `mfc_lean_ok` (1213), `mfc_lean_move`, `mfc_fast_xfer` (1268), `mfc_fast_list` (1307) |
| Licença | MIT. Pode ser incorporado num projeto GPL-2.0, mantendo o aviso de copyright |

**Como funciona [código].** `mfc_diag()` consulta uma vez, por geração do ambiente, se alguma sonda está ligada. Se nenhuma está, GET e PUT simples fazem só o que é funcional: validação de tamanho, alinhamento e página, limite de repetição, cópia, coerência do PUT, gancho do PUT e tag.

**Situação no GOW3 [código].**
- `mfc_do_transfer` (`spu_dma.h:176`) e `mfc_submit` (`spu_dma.h:1084`) têm 22 e 24 pontos com `getenv` guardado em variável estática. São contagens de pontos no texto; nem todos executam em cada DMA.
- Fora o `getenv`, há trabalho por transferência: `spu_ls_watch_list` a cada GET, comparações do detector POISON-DMA a cada PUT e `g_wwstrace_on` (TLS).
- O executor Wws emite seus DMAs por `spu_wrch` (`gow3_wws_exec.c:82-87`), logo passa pelo mesmo caminho. A exceção já existente é o `GOW3_WWS_ATALHO`, só para os GETs do módulo.

**Adaptação necessária.**
1. Retirar a exclusão de `policy_mode`. No GOW3 ela guarda só o rastro `[spurs-pm]` (`spu_dma.h:1684`), que já se cala depois de 96 linhas. Conferir também o contador `g_wws_batch_gets` (`image_id == 2`, LSA 0xC00).
2. Preservar o que é próprio do GOW3 e não existe no original:
   - `spu_overlay_get_unchanged` e `spu_overlay_note_get` com o deslocamento parcial (`get_skip`);
   - `spu_put_copy`, que corrige o desync da FIFO (`SPU_PUT_HOLE_ORDER`);
   - o PUT em duas passagens, sem e com lock, por linha reservada, e `spu_lockguard_check`;
   - `spu_coh_prefault_*`, contra o deadlock com faltas do RSX;
   - `SPU_DMA_PROT_OK` e a captura `g_spu_jobcap_live`.
3. Manter um único contador de repetição entre os dois caminhos. Com contadores separados, o port teve uma SPU parada por engano [publicado].
4. Listas (`GETL`) só numa segunda etapa.

**Evidência [publicado, *Demon's Souls*].** 34,1 → 37,7 q/s com o primeiro commit, A/B dentro da mesma execução, três rodadas por lado. 141,2 → 150,3 q/s com as mudanças dos auxiliares do segundo. Lá, a SPU que melhorou era a que fechava o quadro.

**Teto no GOW3 [inferência].** Em 13/11 o perfil dava DMA ~5% e canais ~3% da thread mais ocupada. Em 15/12, o runtime inteiro era 28% da EDGE. O ganho possível é uma fração do primeiro número, não do segundo. Parte já foi reduzida desde então.

**Contra-evidência a respeitar.** Em `docs/99` do port, tirar só o prólogo frio de `mfc_fast_xfer` (quadro de 456 → 88 bytes) não moveu o quadro. O ganho veio de pular as sondas e as buscas.

**Riscos.** Perder um efeito colateral funcional escondido entre as sondas. É o motivo de listar os itens acima.

**Complexidade:** 1 a 3 dias de trabalho humano, incluindo a exatidão.

**Teste.**
1. Contador: DMAs por quadro por wid e fração que seria enxuta.
2. Sonda TSC em `mfc_submit`, nunca em A/B.
3. Exatidão: `SPU_JOBCAP`/`SPU_JOBREPLAY` com DMAs sem diferença; modo sombra que confere o destino pelos dois caminhos.
4. Chave `SPU_MFC_LEAN=0/1` lida uma vez, mesmo executável.
5. 30 inicializações, triagem e, se couber, A/B pelo protocolo vigente.

### O2. Acordar só a SPU que recebeu trabalho (P1)

| Campo | Conteúdo |
|---|---|
| Categoria | Redução de overhead; 1% low; adaptação simples a intermediária |
| Origem | https://github.com/sp00nznet/ps3recomp, `e85647a33ce5f9391788f0e3f52ab395a7fe6a89`, PR #819, commit `fcfc30540b3fc4bb6471637cc6b33647d2cc3f12` |
| Arquivo e funções | `libs/spurs/cellSpurs.c`: `spurs_worker_wake_option_read` (2121), `spurs_pm_worker` (2138), despacho com `WakeConditionVariable(&slot->wake)` (2256) |
| Licença | MIT |

**Problema no GOW3 [código].** `cellSpurs.c:2439` acorda **todas** as threads em `si->wake` a cada despacho, e 2287 faz o mesmo quando uma termina. As duas chamadas ocorrem com `si->lock` exclusivo preso, então quem acorda disputa essa trava antes de dormir de novo. As linhas 513 e 597 também usam a mesma variável.

**Evidência [publicado].** Teste sintético em macOS ARM, 6 pistas: do pedido ao início, p50 de 35 µs → 11 µs, com 8.327 → 0 acordadas inúteis. Não é medida em jogo nem no Windows.

**Limite importante [código].** `SPURS_PM_STICKY=1024` reexecuta o mesmo workload sem voltar ao kernel, e o histórico registra ~1,3 µs entre execuções. O ganho só existe nas trocas reais de workload.

**Complemento [princípio].** Acordar depois de soltar a trava. O VODKA fez isso no próprio agendador (`CHANGELOG.md`, 0.9.0, "Subrender scheduling"). É GPL-3.0: aproveitar só a ideia.

**Teste.**
1. Contar, por segundo, despachos, acordadas e acordadas sem trabalho.
2. Medir o tempo entre `slot->busy = 1` e a entrada em `spurs_pm_worker`, por wid.
3. Se as acordadas inúteis forem poucas, encerrar sem implementar.
4. Senão: chave no mesmo executável, 30 inicializações, triagem.

**Risco.** Despertar perdido e travada na abertura. Vigiar o label 0x51.

### O3. Dividir o envio à GPU no fim do passe (P1)

| Campo | Conteúdo |
|---|---|
| Categoria | FPS reais; 1% low; adaptação simples |
| Origem | https://github.com/pixl27/ProjectReLink, `54c76d55c8182a9eaca0db82a12c438842236038` |
| Arquivo e função | `gpu/vk/vk_replay.cpp`: `maybe_split` (2943) e o comentário que a precede (2882-2942) |
| Licença | GPL-3.0-or-later. **Não incorporar código.** Só o princípio, com implementação própria |

**Princípio [código].** Uma parte termina no primeiro ponto em que o jogo já encerrou o passe de desenho, a partir de 120 desenhos ou despachos, com teto de 512. A primeira parte da submissão é mais curta (32), para a GPU começar cedo.

**Situação no GOW3 [código].** `PS3_RSX_SUBMIT_DRAWS` (`ps3recomp-gpu-1.patch`, por volta da linha 100469) conta 250 desenhos e chama `flush_command_queue()` onde estiver, mesmo no meio do passe. O corte no meio fecha e reabre o passe.

**Evidência [publicado, outro jogo e outra máquina].**
- Corte no fim do passe contra corte a cada 240: mais rápido nas 9 rodadas pareadas de uma cena. Quadros ≥ 50 ms ao andar: 44 → 20.
- Comentário da linha 2947: numa **RX 9070 XT**, a mesma placa da máquina de medida, a GPU ficava ociosa ~4,9 ms por quadro antes da primeira gravação com desenho.

**Hipótese para o GOW3.** Trocar parte dos cortes no meio por cortes na mudança de alvo, com a primeira parte curta, reduz a espera da GPU sem o custo de reabrir o passe. Se os passes longos do GOW3 (p90 ~2000 desenhos) não tiverem pausa interna, o teto por contagem continua necessário e o ganho pode ser nulo.

**Conferência local.** O RPCS3 já envia em alguns pontos de troca de alvo. Contar quantos envios ocorrem em fronteira e quantos no meio.

**Teste.** Mesmo executável, três modos: 250 atual; fronteira ≥ 120 com teto 250; igual, com a primeira parte de 32. Medir a espera da GPU e do `rsx::thread` com as sondas de 23/12, fora do A/B.

### O4. Uma `VirtualQuery` marca todo o trecho confirmado (P1)

| Campo | Conteúdo |
|---|---|
| Categoria | 1% low; aproveitamento quase imediato |
| Origem | https://github.com/JonathanDC64/ps3recomp, commit `71af2926c8f50ac51dedd1036f2601ece4de4870` |
| Arquivo e funções | `runtime/spu/spu_dma.h`: `mfc_mark_committed_run` (68), `mfc_ea_range_commit_slow` |
| Licença | MIT |

**Problema no GOW3 [código].** `mfc_ea_range_committed` (`spu_dma.h:41`) marca só a página de 64 KB consultada. Cada página nova custa uma chamada ao sistema. Além disso, o bit é gravado com `|=` não atômico: duas threads podem perder uma marca. A consequência é refazer a consulta, não corromper dados.

**Evidência [publicado].** Mais de 1.000 chamadas numa caminhada de 3 minutos, 0,4 ms em média e até 3 ms, caindo para 16. Sumiu o quadro de 10–17 ms no início da caminhada.

**Hipótese para o GOW3.** Parte dos picos na chegada de inimigos pode vir daí. O histórico já atribui picos de 10–27 ms à trava do cache de texturas. **São causas diferentes; medir antes.**

**Cuidados.**
- Com `SPU_DMA_PROT_OK=1`, páginas protegidas pelo RSX também contam como válidas. `VirtualQuery` devolve trechos de mesma proteção, então os trechos serão menores que no port.
- O argumento "nada desfaz a confirmação de memória" precisa ser verificado na ponte do RPCS3, que controla a memória do jogo.

**Teste.** Contar chamadas de `VirtualQuery` por quadro e a duração de cada uma, na janela de 120 s. Se quase todas ocorrerem antes da janela, o efeito no A/B será nulo. Nesse caso, avaliar só por robustez.

---

## 3. Oportunidades P2

### O5. Tentativas de `usleep` curto sem ceder o núcleo
- **Origem:** JonathanDC64/ps3recomp `65c48762932575f56c6894c957110ea29be7af59`; `runtime/syscalls/sys_timer.c`, `usleep_yield_us` (132), `usleep_short_in_place` (141), `sys_timer_usleep_impl` (198). MIT.
- **Mecanismo:** `SwitchToThread` entrega o núcleo a outra thread por um quantum inteiro. No port, 1 em 40 chamadas de `usleep(1)` levava 0,05–1,7 ms [publicado]. A troca por `pause` reduziu os quadros de física de 7,34 para 6,96 ms.
- **GOW3 [código]:** `sys_timer.c:284` usa `SwitchToThread` em toda espera abaixo de 1 ms. A thread principal sonda a lista com `usleep(30)`.
- **O que já foi testado:** `PS3_USLEEP_CAP_US` (encurtar a espera), neutro na média, marcado "não repetir".
- **Hipótese nova:** a cauda, não a média. Primeiro um histograma do atraso real além do pedido. **Se menos de 1 em 1.000 passar de 100 µs, encerrar.** Num 5950X com núcleos livres, é provável que seja pequeno [inferência].
- **Complexidade:** baixa. **Risco:** uma thread a mais girando.

### O6. Contagem de reservas abertas do PPU
- **Origem:** sp00nznet/ps3recomp PR #732, `585c8efa1ea6e6cca6b01bd8e9978930ab6828f8`; `runtime/ppu/ppu_loader.cpp`, `ppu_resv_open_note` (1046), `ppu_resv_line_clear` (1075), `ppu_resv_break_line` (1107). MIT.
- **GOW3 [código]:** `ppu_resv_break_line` (`ppu_loader.cpp:981`) percorre os contextos PPU registrados em cada aviso de escrita, chamada de `spu_coherency.c:474` e `:542`, em geral com o lock de linha preso. O índice de donos do GOW3 (`SPU_COH_IDX`) cobre só os contextos SPU.
- **Evidência [publicado]:** ~8% da thread principal num título com muito SPURS.
- **Conferência local:** quantas threads PPU ficam registradas e ciclos por chamada. Exige mudar o código gerado para `lwarx`/`ldarx`.
- **Prioridade contida** porque tirar trabalho do lock deu neutro quatro vezes no GOW3.

### O7. Busca de funções do sistema por índice
- **Origem:** JonathanDC64/ps3recomp `3ee06113b7e3995e494d643daf28cfb15f6cb91a`; `runtime/ppu/ppu_hle.cpp`, `hle_hash_find` (73), `hle_ctx_find` (134). MIT.
- **GOW3 [código]:** `ps3_hle_call` (`ppu_hle.cpp:255`) faz duas buscas lineares (703 e 725).
- **Evidência [publicado]:** 1,1% da thread mais carregada; os autores dizem que sozinho não move o quadro.
- **Uso sugerido:** candidato do pacote por acúmulo. O PPU limita o início do combate de Gaia. Contar chamadas por quadro antes.

### O8. Compilação de shaders em prioridade baixa
- **Origem:** RPCS3 `9dd8e64eb3e9e7ad6018e968433374bafe40fe23` (31/10/2026), `rpcs3/Emu/RSX/VK/VKPipelineCompiler.cpp`, `pipe_compiler::operator()`. GPL-2.0, compatível.
- **GOW3 [código]:** a ponte vem do RPCS3 `1b336f41f` (18/10/2026) e não tem a mudança. É uma linha.
- **Alcance:** o protocolo usa cache quente, então não deve aparecer no A/B. Medir como "primeira partida", com cache frio.

### O9. Conferir onde o perfilador muda o gargalo
- **Origem:** `docs/83` e `docs/63` do port (MIT), https://github.com/JonathanDC64/DemonsSoulsRecomp, `5dad9e7ae72250fc80b5b3daab64bb7c665c7042`.
- **Achado [publicado]:** nas janelas com perfil, a thread da FIFO fechava o quadro; sem perfil, era outra. Um corte parecia render +6,5% e rendia +2,3%.
- **Aplicação:** repetir a conclusão "a EDGE cobre ~85% do quadro" por atraso controlado, sem amostrador. O GOW3 já tem os testes de sensibilidade. Falta incluir uma chave nula como controle em cada bateria.

---

## 4. P3 e P4 (uma linha cada)

| P | Origem | Princípio | Observação |
|---|---|---|---|
| P3 | JonathanDC64/ps3recomp, `spu_lifter.py`, `lift_region` (648), `--regions`; MIT | Vários trechos SPU num só corpo, com saltos internos | O GOW3 tem a opção na ferramenta; não achei uso no build. −24% nas amostras de uma imagem, sem mudar o quadro [publicado]. No GOW3, a fusão maior já piorou 5% |
| P3 | hedge-dev/XenonRecomp `ddd128bcca99fe8bfbb99bea583c972351fa6ace`, `recompiler.cpp:271-294`; MIT | Registradores não voláteis como variáveis locais, pela ABI | O GOW3 já usa locais nas funções quentes. A forma por ABI travou no lado SPU. Só com prova por função |
| P3 | rexglue/rexglue-sdk `62ca06cdb403dcd7c3b87407d8295d6ec90d5e60`, `src/codegen/stack_forwarding.cpp` (66, 78); BSD-3 | Reaproveitar o valor gravado na pilha sem reler a memória | Só no PPU. Exige invalidar em chamadas e gravações de outros endereços |
| P3 | JonathanDC64/ps3recomp `5c915bbe196e43b045d871f5c67ef0788239f34e`; MIT | Remover a pilha de chamadas virtuais que ninguém lê | O GOW3 ainda a grava (`ppu_loader.cpp:2887`). Um teste usa o contador; ajustar junto |
| P3 | sp00nznet/ps3recomp, `runtime/memory/vm_watch.c`, `vm_watch` (324), `vm_clean_since` (391); MIT | Provar que dados não mudaram por época de página, sem comparar | Conflita com a proteção do RPCS3 e com a do módulo reenviado |
| P3 | RPCS3 `5a56107830e2331ec1907661adea9be0ec016ac5`; GPL-2.0 | Ordenar corretamente a herança de superfícies | Correção de imagem, não desempenho. Útil se surgir erro de superfície |
| P3 | JonathanDC64/ps3recomp `253d83c5c244dcb67a0f021bca6a40dc7c64180a`; MIT | SPU ociosa lê só uma palavra, com pausa crescente, em vez de reservar a linha | Específico do anel daquele jogo. Procurar equivalente no RsxSync |
| P4 | Sacrappy/HeyListen `6c31a9350f20810e7d344c69365512a4f3ecdc95`, `precompile_run`; GPL-3 | Lista de pipelines vistos, recompilada em segundo plano | O RPCS3 já tem cache próprio |
| P4 | NX2navi `5256959200d2de80123c7f08efa08c77d8b3d696`, `docs/architecture.md:26` | `MEM_WRITE_WATCH` do Windows para saber quais páginas mudaram | Ver licença na seção 6 |
| P4 | VODKA 0.9.2, `CHANGELOG.md:13` | Um só prazo dividido entre o flip e o Present | Só quando houver limite de quadros estável |
| P4 | VODKA 0.9.0, `CHANGELOG.md:165` | Destruir recursos da GPU fora das travas de gravação | Conferir se ocorre na trava do cache de texturas |
| P4 | RT64 `d9817c68ffd7328cd0af383af124971489366e18`; MIT | Shader genérico enquanto o específico compila | O RPCS3 já tem interpretador de shaders |
| P4 | N64Recomp `598ce2080004a5672d604dceadbda436045307b7` e N64ModernRuntime | Substituir funções em um arquivo à parte, para mods | Para depois da 1.0 |

---

## 5. O que não vale repetir

| Ideia | Evidência |
|---|---|
| Eliminar o lock da gravação coerente do PPU | +0,4% (p 0,37) no port, `docs/78`. O caminho já tinha congelado o jogo antes |
| Todos os registradores SPU em variáveis locais, em corpos grandes | −18,5% e −12,7% no port, `docs/80`: até 84 registradores para 16 do x86 |
| Laço SPU nativo que não fecha o quadro | 13% das instruções da SPU a menos, sem efeito no quadro, `docs/80` |
| Índice de donos de reserva SPU | O GOW3 já tem (`SPU_COH_IDX`) |
| Tirar as sondas da memória local da SPU | O GOW3 já tem (`SPU_LS_NODIAG` no build) |
| Anel do `spu_depth_guard` por thread | O GOW3 já evita a escrita compartilhada no caso comum |
| RPCS3 `63f197d8b` e `aedd962d4` | Corrigem código criado em 29/10, depois do commit da ponte. Não se aplicam |
| RPCS3 `c3e2fff03` (retomada de pacote da FIFO) | Afeta só os modos atômicos. A ponte usa o modo rápido por padrão (`ps3recomp-gpu-2.patch:2859`). Aplicar antes de qualquer teste no modo atômico |

---

## 6. Licenças

| Projeto | Licença | Incorporar código no GOWPS3 (GPL-2.0-only)? |
|---|---|---|
| ps3recomp e fork do *Demon's Souls*; DemonsSoulsRecomp | MIT | Sim, com aviso |
| XenonRecomp, N64Recomp, RT64 | MIT | Sim, com aviso |
| ReXGlue SDK | BSD-3 (parte derivada do Xenia) | Sim, com avisos |
| RPCS3 | GPL-2.0 | Sim. Conferir o cabeçalho de cada arquivo |
| Longshot, Hookshot, ReLink, HeyListen | GPL-3.0 ou posterior | **Não.** Só princípio |
| PS2Recomp, Unleashed Recompiled, Zelda64Recomp, N64ModernRuntime, RecompLauncher, VODKA | GPL-3.0 | **Não.** Só princípio |
| NX2navi | MIT na base; **adições com todos os direitos reservados** (`LICENSE-ADDITIONS`) | **Não.** Tratar como proibido até separar arquivo por arquivo |
| Ocarina Recomp | GPL-3.0 e um segundo arquivo MIT | Licença pendente |

Isto é leitura técnica das licenças, não parecer jurídico.

---

## 7. Dúvidas e conferências locais

1. **Documento público atrasado.** O `ESTADO_ATUAL.md` de 26/12 diz que o A/B do C3 está em andamento. O resumo do Celso diz que terminou sem aprovação e com uma trava nova da GPU em uma rodada. Atualizar no envio de 29/12.
2. O1: medir quantos DMAs da EDGE e da wid 4 passam por `mfc_submit` depois do executor e do atalho.
3. O2: contar as acordadas inúteis com `SPURS_PM_STICKY=1024`.
4. O3: contar envios em fronteira de passe e no meio.
5. O4: contar `VirtualQuery` dentro da janela medida.
6. O runtime local pode já ter algum destes itens em ramo não publicado. **Conferir fila, notas e ramos antes de implementar.**

**Durante a validação iniciada às 12h18 de 27/12:** não compilar, clonar nem indexar na máquina de teste. Este pacote pode ser lido sem isso.

A pesquisa não autoriza integração. A IA local continua a única responsável pelo jogo, builds e medições.

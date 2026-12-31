# Conferência local do pacote da nuvem (27/12/2026, durante a cadeia_aev: só leitura leve)

Pacote e inventário copiados para esta pasta. Nada compilado, medido ou varrido. A pesquisa não autoriza integração.

## O1 — caminho enxuto de DMA (P0 no pacote)
- JÁ EXISTE MEDIDA LOCAL. Sonda de DMA de 24/12 (ramo local sonda-dma 773944ca..4ab65ec0, contagem em
  mfc_do_transfer, por onde passam mfc_submit e os elementos de lista; logs/dmah_resumo_{h,g}.txt), Gaia por quadro:
  EDGE wids 8/9/10 ~356 mil transferências/s cada (GET 330 mil, 54% <= 128 B, ~134 ns cada com a sonda), 1,29
  ms/quadro cada; wid 4 ~355 mil/s, 0,72 ms/quadro (66% <= 128 B, 75 ns). A sonda custa ~8% e infla a parte fora da cópia.
- Perfil SEM sonda (24/12 08h53): a sobrecarga fora da cópia (coh_notify_write, mfc_channel_write, coh_is_reserved,
  mfc_do_transfer, put_copy/notify/overlay) soma 3,9% (horda) / 3,4% (Gaia) da wid 9. Teto de um caminho rápido ~metade
  = 0,2-0,4 ms/quadro da cadeia EDGE, abaixo do limiar de 0,5 ms/quadro; decisão de 24/12: não desenhar (registrada
  "a confirmar pelo Celso").
- policy_mode: confirmado no código local (spu_dma.h:1684 só o rastro [spurs-pm]). Se feito, a exclusão do port não
  serve (EDGE roda com policy_mode).
- O que falta medir (contador, máquina livre): a divisão exata mfc_submit x lista x atalho Wws por wid (a sonda de
  24/12 contou no mfc_do_transfer, depois do atalho). O getenv já é lido uma vez (estáticos); o custo das sondas
  desligadas já está dentro dos 3,4%, ou seja, o argumento do port ("pular as sondas") não cria teto maior aqui.
- Hipótese nova que justificaria nova tentativa: só se o contador mostrar parcela por transferência maior que a
  do perfil (por exemplo o spu_ls_watch_list por GET ou o POISON por PUT não aparecendo no perfil por estarem inline).

## O2 — acordar só a SPU que recebeu trabalho (P1)
- CÓDIGO CONFERIDO (ps3recomp roteiro 30419052, libs/spurs/cellSpurs.c): despacho :2439 e fim de execução :2287 fazem
  WakeAllConditionVariable(&si->wake) com si->lock exclusivo preso; trabalhadores (:2184) e o kernel (:2328, espera
  de 1 ms) dormem na MESMA variável. NUNCA TESTADO no GOW3 (fila/HISTORICO: SPURS_PASS_US e SPURS_IDLE_BACKOFF são
  outra coisa: duração do giro e recuo, já sem ganho). Não é repetição.
- Onde agiria: na "devolução ao kernel" do rastro v4b de 22/12 (logs/wt4b_g200.txt): ~2% das lacunas, 35-150 us cada,
  2,0-2,4 ms/quadro por thread da EDGE no Gaia (0,33 na horda), descrita como espera por trabalho + dois despertares.
  A parcela que é despertar (b) x falta de trabalho (a) NÃO está separada.
- Rastro v4/v4b (pergunta 2 do Celso): tem o início/fim de cada execução na SPU (tipo 4), chamadas HLE do PPU (22),
  syscalls que soltam esperas (21), canal de SPU pronto (23) e a decisão de reexecução (33). NÃO tem o instante em que o
  trabalho da EDGE fica disponível (escrita do PPU/SPU na cadeia de jobs ou no contador ready, nem o slot->busy=1 do
  despacho). Possível parcial pelo tipo 22 (se a cadeia é chutada por uma chamada HLE) — a conferir no rastro com a
  máquina livre (arquivo de 200 MB). Sem esses instantes não se estima (b).
- CONTADOR PROPOSTO (sonda local, desligada por padrão, nunca em A/B): por instância/wid, os instantes T_pronto (o
  kernel vê o trabalho: leitura do ready/kick que leva ao despacho), T_busy (slot->busy=1) e T_entra (o trabalhador sai
  do Sleep e chama spurs_pm_worker); contagem de despertares e de despertares sem trabalho (acordou, slot ocioso,
  voltou a dormir); por quadro: soma de (T_busy - T_pronto) e (T_entra - T_busy). (b) = T_entra - T_pronto. Critério
  registrado antes: O2 só vira candidato se (T_entra - T_busy) nas threads da EDGE somar >= 0,5 ms/quadro no Gaia ou se
  os despertares sem trabalho forem >= 30% do total com disputa de si->lock visível; senão encerrar sem implementar.

## O3 — corte do envio à GPU no fim do passe (P1; ReLink GPL-3.0: só o princípio)
- CÓDIGO LOCAL (notas_0b2f072e/cand_submit_draws_ps3recomp.patch, integrado): conta desenhos desde o último envio
  (zerado em todo flush) e envia a cada 250, mesmo no meio do passe. O próprio comentário registra que, sem o corte, o
  passe já chega à GPU num envio na troca de alvo. Ou seja, o corte em fronteira já existe; o que o O3 traz de novo é
  (i) preferir esperar a fronteira quando faltam poucos desenhos e (ii) a primeira parte curta (32) no começo do quadro.
- Contra-evidência local: o +0,9/+1,3 q/s do SUBMIT_DRAWS veio de a leitura do MLAA não esperar o passe inteiro;
  a fronteira pura não teria dado esse ganho nos passes longos (p90 ~2000 desenhos).
- Falta (máquina livre): contar envios em fronteira x no meio e a ociosidade da GPU antes do primeiro desenho por
  quadro (sondas de 23/12). Teste possível com chave no mesmo exe (precisa build).

## O4 — VirtualQuery marcando o trecho inteiro (P1)
- CÓDIGO CONFERIDO (spu_dma.h:41-81): cache por bitmap de páginas de 64 KB; só o 1º toque por página paga VirtualQuery.
  SPU_DMA_PROT_OK=1 é PADRÃO (gow3_build.py:1029), então páginas protegidas pelo RSX também entram no bitmap: no regime
  de combate o custo deveria ser só dois testes de bit. O |= não atômico pode perder uma marca (refaz a consulta, sem
  dano). Pico provável só na entrada de regiões novas (carga), fora da janela de 120 s.
- Falta: contador de VirtualQuery por quadro dentro da janela (barato). Se ~0 no combate: encerrar (no máximo
  robustez: marca atômica).

## P2 citados, rápido
- O5 usleep curto: PS3_USLEEP_CAP_US já neutro; hipótese de cauda nova -> histograma primeiro (critério do pacote:
  < 1/1000 acima de 100 us encerra).
- O6 ppu_resv_break_line: no perfil da EDGE (e4i) 0,83% -> teto pequeno; tirar trabalho do lock deu neutro 4x.
- O7 HLE por índice: contar chamadas por quadro antes (o PPU limita o início do combate de Gaia).
- O9 controle nulo nas baterias de sensibilidade: concordo; vale como regra de método.

## ORDEM PROPOSTA (pelo tempo evitável no caminho crítico; só contadores até o Celso aprovar)
1. O2 — contador T_pronto/T_busy/T_entra + despertares inúteis. Única oportunidade nova cuja parcela-alvo no caminho
   crítico já medida é grande (2,0-2,4 ms/quadro por thread da EDGE no Gaia, a parte de despertar desconhecida).
2. O3 — contagem fronteira x meio e ociosidade da GPU no início do quadro (sondas existentes de 23/12). Age no
   lado GPU/leitura do MLAA que já deu ganho aprovado.
3. O1 — contador mfc_submit x lista x atalho por wid; teto já estimado 0,2-0,4 ms/quadro (24/12). Só vira
   candidato com parcela nova.
4. O4 — contador de VirtualQuery na janela; provavelmente encerra.
Tudo depois da cadeia_aev (sem build nem varredura durante as rodadas).

# Relatório consolidado do GOW3 nativo: 15/10 a 29/12/2026

> Documento datado. Versão pública: sem dados do jogo, endereços, logs ou caminhos locais. O estado atual está em
> [ESTADO_ATUAL.md](../estado/ESTADO_ATUAL.md); o método, em [MEDICOES.md](../medicao/MEDICOES.md).

Escrito em 29/12/2026 só com registros existentes. Amplia, e não substitui, o
`RELATORIO_2026-12-29.md` (24 a 29/12).

**Como ler**
- **Medido**: número tirado de rodada ou contador. **Registrado**: resultado ou decisão escrito na época.
  **Inferência**: conclusão tirada das medidas. **Hipótese**: explicação ainda sem prova.
- *Compila*, *roda* e *validado* são três coisas diferentes. *Triagem* (4 a 20 pares) só escolhe o que vai adiante;
  *A/B oficial* (16 pares até a manhã de 24/12; 60 pares desde a série da C2 iniciada nesse dia) é que decide.
- *Inconclusivo* não quer dizer "igual". Ganhos de datas ou protocolos diferentes não se somam.
- "q/s" = quadros reais por segundo. Máquina de todas as medidas: Ryzen 9 5950X e Radeon RX 9070 XT.
- **Fontes:** [EA] [ESTADO_ATUAL](../estado/ESTADO_ATUAL.md) · [ME] [MEDICOES](../medicao/MEDICOES.md) · [HI] [HISTORICO](../historico/HISTORICO.md) ·
  [VA] [VALIDACAO](../medicao/VALIDACAO.md) · [RE] [REPRODUTIBILIDADE](../tecnico/REPRODUTIBILIDADE.md) · [RP]
  [relatório de 24 a 29/12](RELATORIO_2026-12-29.md) · [RL] registro local do projeto, não publicado · [git] commit.

---

## 1. Resumo executivo

**Onde estamos.** O executável do PPU está todo traduzido (11.482 funções) e o jogo roda nativo no PC: abertura, vídeos,
menu, combate e saves funcionam nas áreas testadas. Não existe beta para jogar do início ao fim, e a campanha depois
da Tumba de Ares nunca foi testada. [README, EA §2, VA]

**Velocidade de referência** (A/B de 23/12, protocolo v1.4, janela de 120 s, cache quente, `exe_sda`, 16 rodadas por
cenário) [ME §9, RL]:

| Cenário | Média | 1% low | p99 | Quadros ≥ 50 ms por rodada |
|---|---|---|---|---|
| Horda de Gaia | **39,53 q/s** | 17,0 | 38,4 ms | 16,8 |
| Início de Gaia (Deus) | **39,89 q/s** | 24,8 | 36,0 ms | 4,1 |

A meta é 60. O marco de 30 foi alcançado em 04/12, no contador da época; 45 e 60 continuam em aberto. Uma instalação
feita só a partir do repositório não chega a esses números: o último teste, de 02/12, deu 18,97 q/s em outra cena e
outro protocolo. [RE]

**Principais ganhos.** De ~10 q/s reais (11/11) a ~35,7 (08/12), no protocolo antigo. Os maiores: listas da EDGE em até
3 SPUs, cópias do antisserrilhado liberadas, AVX2 no PPU, um módulo SPU que rodava interpretado e a segunda instância
do SPURS com 2 SPUs. No protocolo atual, dois ganhos foram integrados: o executor da wid 4 (17/12) e o envio à GPU a
cada 250 desenhos (23/12). **Desde 23/12 nenhum ganho novo foi integrado.**

**Problemas abertos**
- **A GPU para de responder.** Seis eventos de GPU sem resposta coincidiram com execuções do projeto. A origem ainda não foi determinada: pode envolver código, driver, hardware ou interação entre eles. Uma
  das execuções era da referência, o que elimina a afirmação "só no C3", mas não inocenta o C3 nem mostra taxas iguais.
  [§5]
- Trava rara na abertura, com o label 0x51 parado em 0.
- A parada de SPUs no menu, vista com a EDGE em 4 SPUs, também ocorreu sem ela: não é exclusiva do candidato. A causa segue
  aberta.
- C3 e EDGE em 4 SPUs seguem suspensos para integração.

**Próximos passos.** Terminar a série de sensibilidade em curso, decidir a janela de medida, fazer a triagem da EDGE em
4 SPUs nos dois cenários e, se ela cumprir a regra, seguir direto ao A/B de 60 pares.

---

## 2. Linha do tempo por semana

Até 11/11 o contador do live draw contava cada quadro **duas vezes**: um "~19 q/s" da época eram ~10 reais [ME §7]. Os
valores desse período estão como foram registrados e não se comparam com os seguintes.

| Semana | Marcos | Velocidade registrada | Travas achadas ou corrigidas |
|---|---|---|---|
| 13–19/10 | 15/10: auditoria e launcher em C++ sobre o RPCS3; no mesmo dia começam a auditoria do ps3recomp e o teste diferencial de funções [git c21c614, d450b47] | — | falhas do RPCS3 no autoteste do CI |
| 20–26/10 | analisador 0.2 a 0.4; ps3recomp v0.16; pesquisa do ecossistema [git f74c92d, c07f368] | — | — |
| 27/10–02/11 | 28/10: **primeira execução no PC**. 29/10: primeira imagem, menu, Novo Jogo e fase do Poseidon [git de930fe, 5f07ea7, 401722f] | contador antigo: ~3 (29/10), ~9 (02/11) | impasse do receptor do SPURS na abertura |
| 03–09/11 | 24 módulos de job traduzidos em uso; float aproximado; quatro núcleos EDGE nativos; opção de PGO | contador antigo: ~12 (03/11), mediana 15,6 (04/11), 17,8 (05/11) | afinidade de threads travava a abertura (04/11); `dcbz` podia perder escrita (06/11) |
| 10–16/11 | 11/11: contador corrigido; ponte com o RSX do RPCS3. 12/11: executor das listas EDGE. 13/11: ponte vira padrão | ~10 reais (11/11) | 15/11: rótulos da ponte gravados fora do lock de linha |
| 17–23/11 | instalação limpa conferida; saves; "caminho direto" da geometria | ~13 (17/11), ~15,2 (21/11), ~15,7 (23/11) | 18/11: desync da FIFO; 19/11: falta do RSX dentro do lock |
| 24–30/11 | listas EDGE em até 3 SPUs (25/11). | ~19,2 (25/11), ~19,7 (26/11) | duas quedas do Vulkan em 24/11, sem causa |
| 01–07/12 | cópias do MLAA, AVX2/FMA no PPU, módulo PIC, Little:2, VMX em SSE, PGO do runtime | ~22,3 e ~24,2 (02/12); ~28,9 (03/12); **~31 (04/12)**; ~34 (06/12); ~35,5 (07/12) | quedas da GPU de 01 e 07/12, só reconhecidas em 29/12 |
| 08–14/12 | skinning novo; reserva da tarefa; protocolos v1.3 e v1.4; pacote pa1 | ~35,7 (08/12, fim do protocolo antigo). v1.4 em 10/12: horda 38,06, Gaia 38,27 | queda da GPU de 09/12, idem |
| 15–21/12 | chat único; C1′ neutro; **E4 integrada (17/12)** | v1.4: 39,18 e 39,22 (17/12) | — |
| 22–28/12 | **envio a cada 250 desenhos (23/12)**; correção do label 0x51; C2, C3a e C3 não aprovados; pesquisa externa; marco pré-beta; protótipo da EDGE em 4 SPUs | v1.4: 39,53 e 39,89 (23/12) | 0x51 de 1 para 2 corrigida; quedas da GPU em 26 e 28/12 |
| 29/12 | envio semanal; A/A da v1.5 completo; sensibilidade em curso | sem número novo | queda da GPU |

Velocidades de 17/11 a 08/12: fase do Poseidon, contador de quadros reais [ME §9]. Commits de 03 a 09/11 em [HI].

---

## 3. Decisões e ordens do Celso

### 3.1 Regras permanentes

| Data | Decisão | Motivo registrado | Efeito |
|---|---|---|---|
| 21/10 (guarda criada, git 8c58693) | Nenhum dado do jogo ou do firmware nos repositórios; cada pessoa usa a própria cópia. Todo envio passa pela guarda `check_no_game_data.py` | direitos do jogo | constantes, sementes, perfis e núcleos derivados ficam locais; a instalação limpa é mais lenta por isso |
| 15/10 | DRM: a auditoria apontou que o RPCS3 traz chaves no próprio código e pediu uma decisão antes de um fork. Texto da decisão: **sem registro** nas fontes lidas | conflito jurídico | na prática, o EBOOT.ELF é gerado pelo RPCS3 do próprio usuário [git 8c58693] e nenhuma chave é publicada [README] |
| 28/10 a 01/11 | Envio semanal aos dois repositórios, às terças. Nunca forçar | ritmo previsível | ainda vigente |
| 11/11 | Pode copiar, adaptar e publicar código do Arnaldo, com créditos e licenças; não republicar o ps3kit à parte | aproveitar o progresso do Ascension | ponte do RSX (GPL-2.0) e executor integrados; ORIGEM_COMPONENTES.md em 17/11 |
| 17/11 | Integrar sem perguntar o que passar em exatidão, estabilidade e desempenho. Nunca enviar ao repositório original do ps3recomp nem à conta do Arnaldo | progresso contínuo | alterações do ps3recomp saem só como patches |
| 18/11 | Missão: 60 q/s reais, com marcos em 30 e 45, sem geração de quadros nem contagem dupla | objetivo do projeto | fila orientada pelo caminho crítico |
| 01/12 | Commits em nome do Celso, com o Claude como coautor; README e LEIA-ME atualizados a cada envio; PRs #1 e #2 ficam com o Celso | autoria e documentação coerentes | vigente |
| 27/12 (registro mais antigo lido) | GPL-3.0 só como princípio, nunca o código | o projeto é GPL-2.0-only | ReLink usado só como ideia |

### 3.2 Condução do trabalho

| Data | Decisão | Motivo | Efeito |
|---|---|---|---|
| 17/11 noite | Fila: FIFO por até 2 dias, módulos EDGE nativos, saves, instalação | ordem de trabalho | desync corrigido em 18/11 |
| 09/12 | **Reserva** com supervisor: só um processo por vez mexe no jogo e nos builds | uma série começou no meio de outro trabalho | medições sem disputa |
| 11/12 | Só Gaia nas séries; Tumba de Ares suspensa até novos saves; Titan guardado como referência | foco | horda e início de Gaia como cenários fixos |
| 24/12 | Versão fixa para jogar, separada das experimentais | separar jogar de experimentar | cópia somente leitura |
| 27/12 | Pesquisa externa na nuvem; conferência local aqui, só com contadores | não pesquisar duas vezes | O1 a O4 conferidos |
| 28/12 | **Marco pré-beta pessoal** congelado, não distribuído | guardar uma versão que funciona | intacto |
| 28/12 | **Medições com o computador em uso**: segundo plano, prioridade normal; medidor só com agregados | aproveitar o dia | validade V1–V6; até 1,5× tentativas (45 para 30, 90 para 60) |

A meta de 60 q/s para a versão 1.0 está na missão de 18/11 e no pedido deste relatório. Um documento próprio que defina a
1.0: **sem registro** nas fontes lidas.

Critérios de interferência (V1–V6): save e amostra corretos; CPU externa até 4 núcleos; GPU externa com média até 25% e
máximo até 50%; E/S externa até 30 MB/s em média; 4.096 MB de memória livre; medidor cobrindo 80% da janela.
[RL]

### 3.3 Método de medição e suas revisões

| Data | Regra | Motivo |
|---|---|---|
| 09/12 | v1.3: horda com save congelado; média como métrica principal; critério fixado antes; A/A para medir o ruído | ganhos pequenos ficavam abaixo do ruído |
| 10/12 | **v1.4**: 120 s desde os ataques, cache quente, ABBA, 16 pares, t ≥ 2,5; dois cenários separados | início do combate era descartado |
| 10/12 | Janela de 60 s reprovada: diferença detectável de 1,22 e 1,19 q/s, acima do limite de 1,1 | critério dado antes |
| 11/12 | Pacote por acúmulo: mudanças exatas pequenas julgadas em conjunto | cada uma sozinha não passa no ruído |
| 15/12 | Inicialização: 30 com sinais de menu e carregamento no log; mais 20 se for trava ou sincronização e o A/B aprovar. Combate: 20+20 por cenário. Ocorrência só no candidato suspende | séries longas de boot não testavam combate |
| 16/12 | Triagem: 4 pares por cenário; média favorável em um cenário sem piora relevante no outro abre o A/B; piora = média além da margem | a métrica da wid 4 oscilava na própria base |
| 23/12 manhã | Assinatura conhecida não descarta uma falha; contagens acumuladas dos dois lados, com IC. Barreira de 180 inicializações limpas (< 1/60) e 900 (< 1/300) | regra do três: zero falhas em n deixa a taxa abaixo de ~3/n |
| 23/12 tarde | A exigência de 900 sai. Entram série ampliada do 0x51 com teste de Fisher, prova da sequência causal, 180 normais | provar o mecanismo em vez de contar boots |
| 23/12 noite | A série ampliada cai de 100+100 para 60+60, **depois de ver o parcial**; vale como apoio, não como confirmação independente | horas de teste paravam no menu |
| 24/12 | C2 com 60 pares por cenário, número fixado antes, sem prolongar | 16 pares não davam precisão |
| 26/12 | **Critério atual**: q/s principal; benefício com IC 97,5% (Bonferroni, dois cenários) em um deles; limite inferior do IC 95% acima de −1% nos dois; secundárias só bloqueiam com o IC 95% inteiro além de −2% (1% low), +2% (p99) e +10% por minuto (≥ 50 ms), cada uma no seu sentido de piora | evitar que um IC largo vete e que uma métrica escolhida depois aprove |
| 27/12 | Toda bateria de sensibilidade leva uma chave nula | separar efeito de custo da sonda |
| 28/12 | **v1.5 candidata**: saves congelados, Deus, janela desde um sinal objetivo do jogo; escolha entre 30, 60 e 120 s, por cenário. Aceita diferença detectável até 25% maior que a de 120 s | encurtar as séries |
| 29/12 11h | Emendas: chave nula dentro de ±1%; a janela da EDGE 10% menor vira meta diagnóstica, não veto; triagem e A/B nos dois cenários | não vetar por métrica intermediária |
| 29/12 12h25 | Emendas com a série em curso: a chave nula só reprova se o IC 95% não contiver zero (acima de ±1% é alerta); A/B da EDGE abre com **um** cenário favorável; 45 tentativas, sem prolongar | 30 trios não têm precisão para provar ±1% |

**O que já fora visto na emenda das 12h25.** Às 10h33 foram listados os totais de quadros por braço de parte da série
da horda, sem q/s de janela, diferença ou IC. As frases anteriores "sem olhar nenhum parcial" estavam erradas e foram
corrigidas no plano, §10.11.

### 3.4 Exceções autorizadas

| Data | Exceção | Motivo | Resultado |
|---|---|---|---|
| 16/12 23h30 | **E4** ao A/B oficial sem passar no critério de triagem da época | o critério (tempo da wid 4) não separava efeito de ruído | aprovada e integrada |
| 17/12 | **O2 antiga** ao A/B apesar da triagem conflitante | sinais opostos nos dois cenários | benefício não demonstrado |
| 23/12 tarde | **C2** ao A/B oficial apesar de bloqueada na triagem | fluidez melhor nos dois cenários | inconclusiva duas vezes |
| 24/12 | Correção do 0x51 **ligada** sem demonstrar ausência de regressão acima de 1% | é correção de trava | ligada, com chave |
| 25/12 | C3 completo como experimento | dados novos de disputa do lock | não aprovado, suspenso |
| 29/12 | Medir a EDGE em 4 SPUs, embora suspensa | só medição; não integra | aguardando a vez |

---

## 4. Candidatos e resultados

Diferenças de q/s = candidato menos base. IC de 95%, salvo indicação. Todos os A/B têm base e candidato intercalados.

### 4.1 Tabela principal

| Candidato (chave) | Hipótese | Data e executável | Testes | Resultado | Decisão |
|---|---|---|---|---|---|
| **W5** | entregar jobs à wid 4 mais cedo | 16/12 | triagem, 4 pares Gaia | 39,01 × 38,91; tempo da wid 4 0,971 | sem ganho demonstrado, desligado |
| **W7 / W8** (primeiras formas da E4) | executor nativo da wid 4 | 16/12 | triagens de 4 pares Gaia | +0,45 e +1,26 q/s | não passaram no critério da época |
| **E4** (`GOW3_WWS_EXEC_WIDS=710`) | idem, forma b260 | 17/12, `exe_e4i` e4489f1f | 1.965 execuções comparadas (única diferença: 3 escritas de canal do atalho, sem efeito nos dados); 50/50 boots; 20+20 combates; 12/12 saves; A/B 16 pares | horda +0,53 (t 2,99); Gaia +0,65 (t 1,67) | **aprovada e integrada** |
| **O1 antiga** | não proteger as páginas de borda do módulo | 17/12 | perfil | piorou; número **sem registro** nas fontes lidas | arquivada |
| **O2 antiga** (`SPU_OVL_PROT_RENDE`) | descansar só a proteção que não rende | 17–21/12 | 30/30; triagem conflitante; A/B 16 pares | horda +0,60 (t 1,90); Gaia +0,69 (t 1,49) | não demonstrado, desligada |
| **C1′ / WrEventAck** (`SPU_ACK_TRAVA_LR`) | não tomar o lock de linha quando dispensável | 15/12, `exe_ec1` 9a5d5bea | teste concorrente; 0 falhas em 54+54 boots; 30/30 com sinais; 104 combates; A/B 16 pares | horda +0,45 (t 1,53); Gaia −0,24 (t −0,75) | neutro, não integrado. A versão pura (C1) foi reprovada no argumento e no modelo |
| **pa1** | `vperm` + folhas de colisão nativas | 11/12, 9350c9fb | sombra com 0 diferenças; série 16 pares | horda +0,57 (t 1,59); Gaia −0,16 (t −0,47) | inconclusivo, desligado |
| **BK20** (`BACKOFF_MS=20`) | girar em vez de dormir na sondagem | 22/12 | 30/30; triagem 4 pares | horda +0,19; Gaia −1,53 (−3,9%) | encerrado |
| **BK0** (`BACKOFF_MS=0`) | dormir desde o início | 22/12 | 30/30; triagem 4 pares | horda +1,02; Gaia +0,29; ≥ 50 ms +3% e +18% | encerrado pela margem |
| **PGO refeito**, runtime / SPU | perfil novo de combate | 22/12 | 30+30; triagem 4 pares | runtime: +0,74 / −0,58 (−1,5%). SPU: +1,03 na horda, mas 1% low −7,6% e ≥ 50 ms +79% em Gaia | encerrados |
| **SK1** | contadores leves no re-run do SPURS | 22/12, 7af060a4 | 30/30; triagem | +0,24 e +0,20, com sinais contrários na fluidez | desligado |
| **Alocador de registradores** da EDGE | menos derramamento para a pilha | 17/12 | leitura do código gerado, sem rodar | opções dão código igual ou sem vantagem | encerrado |
| **AVX-512** | mais registradores | 17/12 | consulta ao processador | o 5950X não tem | não aplicável |
| **Tradutor da função mais quente da EDGE** | o tradutor infla os valores vivos | 17/12 | modelo do compilador (estimativa) | o excesso vem do programa original; a função é ~3% da EDGE | encerrado sem mudança |
| **Envio a cada 250 desenhos** (`PS3_RSX_SUBMIT_DRAWS`) | adiantar a cópia que o MLAA espera | 23/12, `exe_sda` 1e8255ab | 30/30; 80/80 combates; A/B 16 pares | horda +0,90 (t 2,01), p99 −1,09 ms; Gaia +1,30 (t 3,42), p99 −0,91 ms, ≥ 50 ms −29% | **aprovado e integrado** |
| **C (map_dma)** (`PS3_RSX_DMA_VIDEO_WHOLE`) | importar a memória de vídeo de uma vez | 23/12 | sonda; 29/30 boots (base 30/30) | esperas do PPU atrás da textura: 46 → 1 e 49 → 0; travou uma vez com a assinatura 0x51 | suspenso; substituído pela C2 |
| **C2** (`PS3_RSX_DMA_VIDEO_PREMAP`) | a mesma importação antes do jogo | 23–24/12, `exe_rl` 1e29456c | triagem; A/B 16 pares; A/B 60 pares | 60 pares: horda +0,2% a +1,9%, ≥ 50 ms −67% a −38%; Gaia **−1,3% a +1,0%** | inconclusiva, desligada. Sem série nova: 41% de chance de precisão suficiente |
| **Receptor do label 0x51** (`PS3_SPURS_RECV_LOCK`) | registro do receptor sob o lock | 23/12, `exe_int` d2cdd852 | reprodução 5/5 × 0/5; ampliada 17/60 × 0/60; 180/180 boots; dois A/B | 7 pares válidos: horda −5,3% a 0,0%. 16 pares: horda −2,0% a +0,6%, Gaia −1,4% a +1,7% | **correção integrada**; regressão acima de 1% não excluída |
| **C3a** (`PS3_SPURS_STICKY_SEM_AVISO`) | soltar o lock sem aviso quando nada mudou | 25/12, `exe_c3a` 8c5a61fb | 30/30; 20+20; A/B 60 pares | posse no ponto −82%; q/s horda −0,2% a +1,9%, Gaia −0,8% a +0,8% | inconclusivo, desligado |
| **C3** (`PS3_SPU_LL_FAIXAS=64`) | dividir o lock global em 64 faixas | 26/12, `exe_c3f` 308b5f11 | testes concorrentes; 29/30 boots; 20+20; A/B 60 pares (59 em Gaia) | horda −0,6% a +1,1%; Gaia +0,1% a +2,0%; 1% low e ≥ 50 ms da horda cruzam a margem | não aprovado e **suspenso** (§5) |
| **EDGE em 4 SPUs** (`SPURS_EDGE_4SPU`) | anel de saída próprio para a quarta SPU | 28/12, `exe_e2c` 8a608ee4 | reprodução 512/512; 30/30 boots; morte e reinício; 40+40 combates; 40 dirigidas | funciona; duas anomalias com a chave; a do menu também foi vista sem ela. **Nenhuma medida de desempenho** | **suspenso para integração**; medição autorizada |

Fontes: [ME §9–11], [EA §4], [VA], [RL].

### 4.2 Pesquisa externa (O1–O9 novos, 27–28/12)

Os nomes repetem os de 17/12, mas são outras ideias.

| Item | Ideia | Conferência | Situação |
|---|---|---|---|
| O1 | caminho enxuto do DMA | por leitura e perfil: teto de 0,2–0,4 ms por quadro; sem contador próprio | encerrado para desempenho |
| O2 | acordar só a SPU que recebeu trabalho | 70–72% dos despertares são inúteis (critério atingido), mas o atraso é de ~0,05 ms por quadro em cada thread da EDGE | adiado |
| O3 | dividir o envio à GPU no fim do passe | GPU ocupada 3,5–3,7 ms por quadro; benefício não demonstrado | encerrado |
| O4 | marcar páginas confirmadas de uma vez | ~4–5 consultas por segundo no DMA e ~72 na verificação de módulos | encerrado; a gravação não atômica é questão de correção, sem frente |
| O5 | `usleep` curto | teto já testado neutro em 20/11 | não aberto |
| O6 | contagem de reservas do PPU | 0,83% do perfil da EDGE | não aberto |
| O7 | busca de funções do sistema por índice | falta contar as chamadas | não aberto |
| O8 | compilar shaders em prioridade baixa | sem conferência registrada | não aberto |
| O9 | controle nulo nas sensibilidades | aceito | virou regra |

### 4.3 Ganhos integrados antes do protocolo v1.4

Contador de quadros reais, fase do Poseidon, cada um sobre a base do dia [ME §9, HI, RL]:

| Data | Mudança | Ganho registrado |
|---|---|---|
| 21/11 | caminho direto da geometria | +0,71 q/s (t 2,3) |
| 25/11 | EDGE em até 3 SPUs | +4,2 |
| 02/12 | cópias do MLAA liberadas | +3,68 |
| 02/12 | RenderJobs e BatchJobList em 2 SPUs | +1,28 (t 10,8) |
| 03/12 | AVX2/FMA no PPU | +2,92 (t 22,8) |
| 04/12 | módulo SPU que rodava interpretado | +2,2 a +3,1 |
| 06/12 | segunda instância do SPURS com 2 SPUs | +1,96 |
| 06/12 | VMX em SSE + RenderJobs em 3 SPUs | +0,86 (t ~3,4) |
| 07/12 | conversões float do host; PGO do runtime | +0,61; ~+1,1 |
| 08/12 | skinning novo da EDGE | +1,49 (t 6,5) |

---

## 5. Estabilidade

### 5.1 Famílias de travada

| Família | Assinatura | Taxa registrada | Causa | Correção e estado |
|---|---|---|---|---|
| **GPU sem resposta** (a "trava nova do C3") | `vk::wait_for_event has timed out!`, 20 s sem quadros e SPUs paradas por transferência repetida; no Windows, LiveKernelEvent 141 | 6 eventos desde 01/12. No A/B do C3: 1 em 120 rodadas do candidato e 0 em 119 da base. Taxa geral, sem duplicação e com cobertura parcial: 2,3 por 100 h de jogo, IC 95% [0,9; 5,1] (§5.2) | não demonstrada (§5.2) | **aberta** |
| **0x51, zero do meio perdido** | label alto, 11 a 16/11 | 7 casos | demonstrada: rótulos da ponte gravados fora do lock de linha | corrigida em 15/11 (`PS3_RSX_STORE_LOCK`) |
| **0x51 de 1 para 2** | ~13 s da abertura, receptor do SPURS perdido (255) | 5 casos no inventário de 23/12; ordem de 1 em 500 para as travas da abertura, sem IC | demonstrada no mecanismo: registro do receptor fora do lock, desfeito por uma escrita de SPU na mesma linha | corrigida em 23/12; reprodução 5/5 → 0/5; 180/180 boots e 64 combates limpos |
| **0x51 de 0 para 1** | ~13 s, receptor presente (11) | 2 casos no inventário + 2 em 26/12 (um com as faixas do C3, um sem) | desconhecida; a correção acima não a cobre | **aberta** |
| **Desync da FIFO** | "Dead FIFO", salto-para-si trocado | 2 em ~340 cenas, depois 2 em 60; uma virou travada | demonstrada: a primeira palavra da linha era gravada antes do resto | corrigida em 18/11; 0 em 40 cenas + 12 rodadas |
| **Falta do RSX dentro do lock** | PPU, RSX e SPUs girando no lock de linha | 2 em ~40 rodadas | demonstrada: a falta esperava a thread do RSX com o lock preso | corrigida em 19/11 |
| **Esperas estouradas isoladas** | uma espera estoura e o jogo **segue** | 3 casos, 22/12, em rodadas de perfil | desconhecida | aberta; não é trava |
| **Quedas do Vulkan de 24/11** | `VK_ERROR_INVALID_EXTERNAL_HANDLE` | 2 no dia, uma sem mudança ligada | desconhecida | aberta; sem evento 141 na data |
| **Combate parado, 20/11** | imagem parada aos ~336 s; SPURS ocioso; flag esperado que não chega | 1 em 13 combates | desconhecida; o índice de coerência foi auditado com 0 faltas em ~350 milhões de avisos | sem repetição registrada |

Inventário de 23/12: 17 ocorrências do 0x51 = 7 (meio) + 5 (1→2) + 2 (0→1) + 3 (esperas isoladas). [EA §5, RL]

### 5.2 A GPU sem resposta: o que se sabe hoje

O evento 141 é o registro do Windows de que um motor da GPU deixou de responder a tempo. A data usada é a de criação do
relatório, porque o Windows reenvia avisos antigos em lote.

| Data | Nº | Configuração | Assinatura no nosso log |
|---|---|---|---|
| 01/12 17h17 | 1 | candidato de um A/B da época | completa |
| 07/12 17h13 | 2 | **lado base** | completa |
| 09/12 11h03 | 3 | rodada avulsa | completa |
| 26/12 08h27 | 4 | C3 ligado | completa |
| 28/12 15h10 | 5 | EDGE em 4 SPUs ligada | o processo terminou sozinho; o log acaba num erro de superfície do Vulkan |
| 29/12 12h27 | 6 | nem C3 nem EDGE em 4 SPUs; braço do atraso da sensibilidade | completa |

**Conclusão.** Seis eventos de GPU sem resposta coincidiram com execuções do projeto. A origem ainda não foi determinada: pode envolver código, driver, hardware ou interação entre eles.

- O evento 141 registra um motor da GPU sem resposta; **não identifica a causa**. Assinaturas semelhantes agrupam
  ocorrências para investigação; não demonstram um mecanismo comum. Em cinco das seis o nosso log termina do mesmo jeito; a de
  28/12 é diferente (o processo saiu sozinho).
- **Referência.** A ocorrência de 07/12 foi no lado base: a assinatura não é exclusiva do C3. Isso não demonstra que o C3 é
  inocente nem que as taxas são iguais.
- **Driver.** Três ocorrências na versão 32.0.32029.2010 (de 19/11 a 17/12) e três na 32.0.32031.5009 (desde 17/12, 04h02).
- **Antes do projeto.** Houve um evento em 22/09, com o driver 32.0.31041.1004. Programa em uso: sem registro.

Exposição de 01/12 a 29/12 13h42, **sem duplicação** (cada segundo de jogo conta uma vez) e com cobertura parcial: ficam fora
108 rodadas sem medidor, as séries de inicialização e as sessões avulsas.

| Recorte | Registros | Horas | Eventos | Por 100 h [IC 95%] |
|---|---|---|---|---|
| Total | 4.634 | 256,5 | 6 | 2,3 [0,9; 5,1] |
| Driver até 17/12 | 2.453 | 152,1 | 3 | 2,0 [0,4; 5,8] |
| Driver desde 17/12 | 2.181 | 104,4 | 3 | 2,9 [0,6; 8,4] |
| Até 24/12, antes de C3 e EDGE em 4 SPUs | 3.347 | 194,5 | 3 | 1,5 [0,3; 4,5] |
| C3 | 160 | 7,6 | 1 | 13 [0,3; 73] |
| EDGE em 4 SPUs | 84 | 4,2 | 1 | 24 [0,6; 131] |
| Braço do atraso da sensibilidade | 52 | 2,5 | 1 | 40 [1,0; 223] |
| C3a | 162 | 7,7 | 0 | 0 [0; 48] |
| Desde 25/12, sem nenhum deles | 822 | 39,6 | 0 | 0 [0; 9,3] |

As falhas ocorreram nas duas versões de driver e também na referência. Isso não identifica a causa nem inocenta candidato algum.
Com uma ocorrência por configuração, os intervalos são largos demais para dizer que as taxas diferem ou que são iguais. As
durações e as cargas das rodadas também variam. C3 e EDGE em 4 SPUs seguem suspensos para **integração**; a **medição**
experimental da EDGE continua autorizada.

> O [relatório de 24 a 29/12](RELATORIO_2026-12-29.md) chamava essa falha de "trava nova da GPU"; ele ganhou uma errata.

### 5.3 As duas anomalias da EDGE em 4 SPUs

| | Em combate | No menu |
|---|---|---|
| O que houve | o processo terminou sozinho aos ~159 s, em combate | parou no menu, com SPUs paradas por transferência repetida |
| O protótipo já agia? | sim | não: o anel novo nem fora preparado |
| Evento 141 | sim, 7 s depois do último quadro | não |
| Leitura | o evento 141 associado é uma pista, não uma causa demonstrada | ocorreu também sem a chave, em outra rodada (abaixo); **causa aberta** |

**Contagem das rodadas com a chave.** Os denominadores são diferentes, e os números não se contradizem:

| Grupo | Rodadas | Anomalias |
|---|---|---|
| Estabilidade em combate, 20 + 20 (contra 40 sem a chave, com 0 anomalia) | 40 | 2 |
| Dirigidas, 20 + 20, só com a chave | 40 | 0, compatível com até ~7% por rodada |
| **Combates completos nas duas séries** | **78 de 80** | faltam as 2 acima |
| Funcionais, soltas | 4 | 0 |
| **Total com medidor (base da exposição)** | **84**, 4,2 h | 2, das quais 1 com evento 141 |
| Inicializações de 70 s (30 no protótipo anterior, 30 no candidato final), fora das 84 | 60 | 0 |

**A parada no menu não é exclusiva da chave.** Em 28/12, a tentativa de gerar um save em Titan, **sem** a EDGE em 4 SPUs, também teve SPUs
paradas por transferência repetida no menu, 4 vezes. Nas duas rodadas a entrada automática não agiu e o jogo ficou no menu
a milhares de quadros por segundo. Que a causa seja essa condição é inferência; um teste curto, com e sem a chave, está na
fila. [RL, E2]

**Comparação com a tentativa antiga de 6 SPUs (08/12).** Não são a mesma falha nem o mesmo experimento:

| | 6 SPUs, 08/12 | EDGE em 4 SPUs, 28/12 |
|---|---|---|
| O que mudava | a instância principal do SPURS inteira passava a 6 SPUs | só as listas da EDGE ganham uma quarta SPU, com anel de saída próprio |
| Resultado | o RSX caía logo depois da abertura, **4 de 4** | 30/30 inicializações no candidato final e 78 de 80 combates completos com a chave (40 de estabilidade + 40 dirigidos) |
| Reprodução | sempre | não reproduzida em 40 rodadas dirigidas |
| Causa | **sem registro**; foi só descartada | aberta |

### 5.4 Tentativa do save em Titan (28/12)

A partida não chegou a começar: o roteiro de entrada procurava o jogo por outro nome de processo e não apertou nenhuma tecla.
A janela recebeu um pedido de fechamento, e a violação de acesso veio depois, no encerramento. Não foi queda em combate. Quem
pediu o fechamento: sem registro. O defeito do encerramento é conhecido (threads do PS3 ainda rodando enquanto a memória é
liberada); não foi observada corrupção de saves, e a comprovação mais ampla está pendente.

---

## 6. Diagnóstico atual do desempenho

### 6.1 O que fecha o quadro

Rastros de 22/12 (instrumentação com custo de pelo menos 4%). [RL]

| Cenário e janela | Quadro típico | Quem termina por último |
|---|---|---|
| Gaia, 200 s | 24,9 ms | EDGE (24,6 ms) |
| Horda, 100 s | 25,6 ms | EDGE (24,9), seguida da wid 4 (23,5) |
| Horda, 140 s | 22,3 ms | wid 4 (21,4), com a EDGE aos 16,8 |

- Em combate firme, o PPU espera as SPUs. Cerca de 40% do seu tempo são giros de espera do próprio jogo e 7 a 15%, esperas
  do sistema (inferência a partir do perfil).
- Na horda, quem fecha muda dentro da janela: EDGE e wid 4 precisam encurtar juntas.
- Nos quadros ≥ 50 ms do início do combate, o trabalho da EDGE dobra e o PPU também calcula mais.

### 6.2 Onde vai o tempo

**Thread da EDGE** (perfil de 24/12, `exe_int`; fração do tempo de parede, não tempo recuperável) [RL]:

| | Código traduzido | Núcleos nativos | Runtime | Cópias | Espera |
|---|---|---|---|---|---|
| Horda | 42,2% | 12,2% | 23,2% | 7,8% | 14,5% |
| Gaia | 41,0% | 11,3% | 21,8% | 7,1% | 18,9% |

- O código traduzido é plano: a maior função tem 3,7%. Nenhum item do runtime passa de ~4%.
- **wid 4** (perfil de 15/12, antes da E4): 54% job e 34% runtime. Na horda de 24/12, a thread provável dela: 34,6%
  traduzido, 18,0% runtime e 44,3% espera.
- **Largura da EDGE** no quadro de Gaia (~26 ms): 3 SPUs em 16,8 ms, 2 em ~5, 1 em 1,0 e nenhuma em 2,8 ms. Com 3 SPUs,
  60 q/s pediria 30% menos trabalho. A quarta SPU ataca os 16,8 ms; o teto do corpo do quadro é ~25% (estimativa).
- **Esperas:** o sono mínimo do Windows custa ~1,08 ms. **Não** há sono único de 6 a 15 ms: o número é uma **soma por
  quadro lento**, sobre as threads de SPU, do último sono de cada episódio de sondagem por DMA. No início do combate deu 6,2 ms em Gaia e
  14,7 ms na horda; nos quadros normais, 0,08 e 1,1 ms; no combate firme, ~1 ms. É limite superior do atraso, e os
  sonos de threads diferentes podem se sobrepor: não é tempo recuperável do quadro. [RL]
- **Lock de linha:** posse total de ~16% de um núcleo; as threads da EDGE giram 2,0–2,3% do tempo, no máximo ~0,45 ms por
  quadro. C1′, C3a e C3 já o atacaram.
- **DMA:** a sobrecarga fora da cópia dá 0,2 a 0,4 ms por quadro. A cópia em si é trabalho pedido pelo jogo.
- **RSX:** a GPU trabalha 3,5 a 3,7 ms por quadro, mas a leitura do quadro pelo MLAA ainda espera por ela 1,0 a 1,9 ms
  (soma entre threads). GPU pouco ocupada não exclui dependência entre as duas.

### 6.3 Não repetir sem hipótese nova

| O quê | Por quê |
|---|---|
| opções do compilador, `-march`, PGO de SPU, alocador | neutros ou piores mais de uma vez |
| AVX-512 | o processador não tem |
| afinidade de threads | travava a abertura; depois, neutra |
| outros números de SPU: EDGE 8:4 sem anel, RenderJobs 7:4, wid 4 em 2, principal em 6 | sem efeito; −0,8; imagem errada; queda do RSX |
| girar ou dormir na sondagem (BK20, BK0) | tira núcleo do trabalho ou piora quadros lentos |
| lock de linha (C1′, C3a, C3) | efeito abaixo do detectável; o C3 só com causa nova |
| C2 | precisão insuficiente com 60 pares |
| PPU no início do quadro (0–3 ms) | código do jogo espalhado; nenhum item ≥ 0,5 ms |
| tirar limites de float | "ganho" falso, imagem amarela |
| A/B dentro da mesma execução | viés de posição; não viu um efeito conhecido |

---

## 7. Repositórios e entrega

**Envios da manhã de 29/12 (só documentação; este relatório foi publicado depois deles)**

| Repositório e ramo | Commit |
|---|---|
| GOWPS3, `native-recomp` (código nativo) | `5cf7fed` |
| GOWPS3, `main` (launcher e README espelhado) | `1a2af29` |
| Repositório compartilhado, `main` | `e871079` |

**Configuração padrão.** EDGE e RenderJobs em até 3 SPUs, BatchJobList em até 2, segunda instância do SPURS com 2 SPUs,
arredondamento para zero nas SPUs, DMA em páginas protegidas liberado e RSX do RPCS3 em Vulkan. Lista completa com o modo
de desligar cada item: [EA §3].

**Instalar a partir do repositório (resumo).** 1) Gerar o EBOOT.ELF com a própria cópia do jogo; 2) aplicar os patches ao
ps3recomp na versão indicada; 3) rodar `carregar`, `traduzir`, `projeto` e `compilar`; 4) gerar os dados locais com
`sementes`, `executor`, `ciclos` e `spupic`, e recompilar; 5) abrir pelo passo `rodar`, que define as chaves. O roteiro
certo é o LEIA-ME.

**O que falta para alguém de fora rodar bem** [RE]
- gerar no PC da pessoa: a lista de funções do PPU, o perfil do runtime e as constantes da wid 4 (hoje à mão);
- fazer o passo `jobs` convergir: na última conferência restavam 22 entradas em 9 módulos;
- os núcleos EDGE locais, que não são publicados;
- testar de ponta a ponta numa máquina de terceiros, o que nunca foi feito.

---

## 8. Em andamento e fila

**Em 29/12, 16h10:** série de sensibilidade da janela v1.5. Cada
trio tem base, chave nula e um atraso conhecido por quadro (1.800 µs na horda, 900 µs em Gaia) e leva ~10 minutos.

| Cenário | Válidos | Tentativas | Limite |
|---|---|---|---|
| Horda | 23 de 30 | 28 (a 18ª inválida, pela queda da GPU) | 45 |
| Gaia | 24 de 30 | 27 | 45 |

Se um cenário não chegar a 30, fica como incompleto e continua com a janela de 120 s.

**O A/A da v1.5** (28–29/12, 30 pares por cenário) já terminou. Com 30 s, a menor diferença detectável projetada para 60
pares ficou menor que com 120 s nos dois cenários:

| Cenário | 30 s | 120 s | Razão em q/s (**a da regra**) [IC 95%] | Razão em % do nível de cada janela |
|---|---|---|---|---|
| Horda | 0,548 q/s = 1,54% de 35,54 | 0,621 q/s = 1,61% de 38,59 | **0,88** [0,69; 1,16] | 0,96 [~0,75; ~1,26] |
| Gaia | 0,395 q/s = 1,09% de 36,35 | 0,532 q/s = 1,37% de 38,73 | **0,74** [0,54; 0,99] | 0,79 [~0,58; ~1,06] |

As duas razões
diferem porque os primeiros 30 s são mais pesados, e a média de q/s ali é menor. A regra registrada antes da série usa q/s. Nas duas unidades a
estimativa fica abaixo de 1,25 e a decisão **não muda**; em porcentagem, porém, a vantagem de 30 s é menor, quase nula na horda.
(IC em %: aproximado, escalando o de q/s pela razão entre os níveis.) Passa o primeiro critério; **não demonstra** que a perda máxima seja de 25%. [RL, §9]

**Fila autorizada, em ordem**
1. Decidir a janela de cada cenário e registrar.
2. Triagem da EDGE em 4 SPUs: 8 pares por cenário e rastros nos dois lados (~3 h).
3. Se cumprir a regra de 29/12 12h25, A/B de 60 pares por cenário. Para com 2 falhas da mesma
   assinatura ou 3 no total no candidato, ou na primeira corrupção atribuível à chave.
4. Qualquer que seja o resultado, a integração continua suspensa enquanto as anomalias não forem esclarecidas.

---

## 9. Riscos e lacunas

**O que pode enfraquecer conclusões**
- **Quedas da GPU.** Podem ter sido contadas contra candidatos sem ser deles, e o contrário também é possível. A partir de
  agora, toda falha de série é cruzada com os eventos 141, nos dois lados.
- **Computador em uso.** Parte dos trios da sensibilidade foi descartada por carga externa; as condições diferem das
  séries noturnas.
- **Medidor.** E/S e paginação são amostras instantâneas, e o trabalho Vulkan do jogo não aparece nos contadores de GPU do
  Windows.
- **Sensibilidade.** Com 30 trios, um viés pequeno da chave nula (abaixo de ~1 a 2%) pode passar sem ser detectado.
- **Triagens de 4 pares.** Descartaram candidatos por margens pequenas; não provam que eram ruins.
- **Um só computador**, dois cenários e uma dificuldade. Nada garante o mesmo resultado em outra placa ou outra fase.
- **Rastros** custam pelo menos 4% e valem para as janelas gravadas. O `GOW3_PROF` exagera o tempo em travas.

**Nunca medido ou testado**
- a campanha depois da Tumba de Ares;
- o desempenho da EDGE em 4 SPUs;
- uma instalação limpa com todos os passos, e qualquer máquina de terceiros;
- áudio, com teste próprio;
- RPCS3 contra o nativo na cena e no protocolo atuais. A comparação de 05/11 ("~85% do RPCS3") usou o contador em dobro e
  não vale; o RPCS3 medido em 11/11 deu 22,06 de mediana na luta de referência antiga.

**Registros incompletos**
- causa da queda com 6 SPUs; número da O1 antiga; texto da decisão sobre DRM; definição formal da versão 1.0; taxa das
  quedas da GPU nas rodadas sem medidor;
- as três quedas de 01, 07 e 09/12 não foram catalogadas na época.

# Decisões e ordens do Celso, em sequência

Como o projeto é conduzido: o Celso decide; a IA da nuvem revisa os relatórios da IA local, confere os repositórios e
escreve as ordens; a IA local executa no PC de medição. Cada ordem abaixo foi discutida, corrigida pelo Celso e só então
enviada. O texto das ordens principais está em [ORDENS_PRINCIPAIS.md](ORDENS_PRINCIPAIS.md).

Decisões de 15/10 a 08/12: tabelas completas no [relatório consolidado, seção 3](../relatorios/RELATORIO_CONSOLIDADO_2026-12-29.md).
Resumo delas no fim deste arquivo.

**Legenda:** *ordem* = instrução enviada à IA local; *regra* = vale daí em diante; *correção* = muda uma afirmação ou
critério anterior.

---

## Dezembro de 2026

### 09–11/12 — método e organização do trabalho
- **Ideias do Longshot (09/12):** absorver só ideias de medição, instalação sem duplicação e testes em cenas diferentes.
  Sem cópia de código. Resultado em [IDEIAS_LONGSHOT](../pesquisa/IDEIAS_LONGSHOT.md).
- **Reserva com supervisor (regra, 09/12):** a retomada agendada começou uma série no meio do trabalho da sessão principal.
  Passa a existir uma reserva com token, supervisor com sinal de vida a cada ≤ 5 min, validade de 30 min e passagem de
  bloco a cada 8 h. Só o dono da reserva mexe no jogo, nos builds e na fila.
- **Protocolo v1.4 (regra, 10/12):** janela do início dos ataques até +120 s, sem descarte; cache de shaders quente com
  hash conferido; dois cenários fixos (horda com save congelado e início de Gaia); ABBA; 16 pares; critério t ≥ 2,5.
- **Janela de 60 s (10/12):** reprovada pelo critério da época.
- **Dificuldade:** o mais difícil disponível no Novo Jogo é Titan (não "Deus"); Titan guardado como referência.
- **Pacote por acúmulo (regra, 11/12):** mudanças exatas pequenas podem ser avaliadas em conjunto: benefício t ≥ 2,5 em
  pelo menos um cenário e nenhuma regressão relevante.
- **PAUSA (regra, 11/12):** só o Celso cria e retira PAUSA; a IA nunca a usa para reordenar a fila. Desbloqueio
  autorizado da PAUSA das 17h22.
- **Tumba de Ares suspensa (11/12):** foco só em Gaia até haver saves novos.
- **Documentação reescrita (11/12):** correções e proposta em
  [documentacao-revisoes](../documentacao-revisoes/); publicada nos dois repositórios.

### 15/12 — chat único e "onde vai o tempo"
- **Chat único (regra):** a retomada agendada é desativada; um único chat conduz tudo. Ordem recorrente: não encerrar o
  turno por terminar etapa ou relatório; só parar por limite técnico, teto de 97% ou permissão indispensável.
- **Frente B:** a cadeia EDGE ocupa ~85% do quadro; a trava global de linha é tomada ~200 mil vezes/s por SPU com ~2% de
  espera. Ordem: candidato WrEventAck (C1′) com argumento de equivalência, teste concorrente e A/B; avaliar travas por
  linha só com medida que sustente a hipótese.
- **Inicializações (regras):** 55 s de boot servem para corrida na partida, não para combate. Série em combate (20+20 por
  cenário) passa a existir. Boots limitados a 50; depois: 30 como triagem e +20 só se o A/B justificar integração de
  mudança em trava/evento/DMA/sincronização. "30/30 = nenhuma falha observada", não estabilidade garantida.
- **Prova de que a chave estava ativa** nas execuções do candidato é obrigatória.

### 16–17/12 — E4 integrada
- **Decisão E4 (16/12):** a triagem não separava efeito de ruído; E4 autorizada ao A/B oficial como exceção registrada.
  Margem de regressão fixada: q/s −1%; 1% low, p99 e quadros ≥ 50 ms +2%; t ≤ −2,5. Exatidão antes de integrar: sombra
  isolada sem repetir DMAs, atômicas ou despertares na memória do jogo.
- **Resultado (17/12):** horda +0,53 q/s (t 2,99), Gaia +0,65; validação diferencial 1965/1965; **integrada**.
- **Envio antecipado (17/12):** constantes do executor geradas localmente a partir do despejo do próprio usuário; o
  repositório leva só o gerador. Campos de protocolo do `.inc` ficam no código.
- **Correções do Celso:** "exato por ser política" ou "por ser opção de compilador" não vale como prova; llvm-mca é
  estimativa; registrar "nenhuma alternativa exata mais rápida encontrada", não "não existe".
- **Diagnóstico por quadro lento (ordem):** registro de espera e despertar (`PS3_WTRACE`), desligado por padrão, nunca em A/B.

### 22–23/12 — objetivo FPS
- **Conclusão orientadora (22/12):** em combate firme, o PPU tem folga; o quadro é fechado pela wid 4 (horda) e pela EDGE
  (Gaia). Só entra na fila o que encurta essas cadeias. Lista de "não repetir sem hipótese nova" registrada.
- **Ordem FPS:** decompor as cadeias críticas; DMA longo; resolução do relógio do Windows; PGO refeito; esperas
  adormecidas (`spu_coh_watch`) com despertar perdido, espúrio, cancelamento e tempo-limite de segurança.
- **Envio a cada 250 desenhos (23/12):** Gaia +1,30 q/s (t 3,42), 1% low t 4,83; **integrado**.
- **Candidato C / C2 (map_dma):** reimportação de cadeias de até 141 MB identificada; C2 (importar a memória local inteira
  na inicialização da ponte, com Vulkan pronto) como caminho principal; C′ não priorizada.
- **Regra de estabilidade revisada:** assinatura conhecida não descarta candidato sozinha nem pode ser ignorada; comparar
  na mesma configuração, com falhas/tentativas e IC; assinatura igual não prova causa igual.
- **Label 0x51:** mecanismo do receptor perdido (CAS fora do lock) confirmado por amplificação; validação focada no
  mecanismo substitui as 900 inicializações: série ampliada pré-registrada com Fisher, prova causal, 180 inicializações
  normais; relação com a correção `prefalta` conferida.

### 24–27/12 — critério de decisão e pesquisa externa
- **C2:** A/B oficial autorizado como exceção; resultado **inconclusivo** (Gaia q/s [−1,3%, +1,0%]); desligada.
- **C3a e C3:** inconclusivos / não aprovados; C3 suspenso.
- **Revisão do critério de decisão (regra, 26/12):** q/s é a métrica principal; benefício com IC 97,5% (Bonferroni) em
  pelo menos um cenário; não inferioridade com limite inferior do IC 95% acima de −1% nos dois; secundárias só bloqueiam
  com piora demonstrada (IC 95% inteiro além de −2% no 1% low, +2% no p99, +10% por minuto nos quadros ≥ 50 ms), cada
  uma no seu sentido; não usar critério alternativo escolhido depois; MDD não é margem de regressão.
- **Investigação externa (27/12):** dividida entre nuvem (fontes de terceiros, VODKA, catálogo) e IA local (conferência
  contra código e registros, experimentos). Ordem aprovada: O2, O3, O1, O4, só com contadores. Controle nulo obrigatório
  em toda bateria de sensibilidade. Resultados em [pesquisa](../pesquisa/).

### 28/12 — pré-beta, v1.5 e operação contínua
- **Marco pré-beta pessoal** congelado.
- **Benchmark v1.5 (candidato):** saves congelados antes do combate; sinal objetivo de início (ativação da onda, não o
  primeiro dano); janela de 30 s; escolha por cenário na ordem 30 → 60 → 120 s, congelada antes de qualquer candidato; A/A
  com 30 pares fixos; regra de adoção: estimativa da razão MDD(janela)/MDD(120 s) ≤ 1,25, validação de sensibilidade com
  atraso artificial de efeito medido e controle nulo, IC por bootstrap pareado apresentado como incerteza (o veto
  adicional de 1,6 não foi autorizado e foi retirado).
- **Operação contínua (regra):** a IA local trabalha o tempo todo, inclusive medições, com o PC em uso, sem roubar foco.
  Critérios de validade por interferência técnica registrados antes (CPU, GPU, disco, memória); par inválido sai inteiro
  da análise de desempenho; limite de tentativas 1,5× os pares válidos; par reposto repete a ordem e vai para o fim; nada
  de capturar teclas, tela ou conteúdo do usuário.

### 29/12 — emendas, estabilidade e relatório
- **EDGE em 4 SPUs:** suspensão impede integrar, não medir. A redução de 10% da janela da EDGE vira meta diagnóstica, não
  veto. A/B abre com média favorável em pelo menos um cenário, sem piora relevante no outro; triagem nos dois cenários.
  Interromper com 2 falhas da mesma assinatura ou 3 no total.
- **Controle nulo (emenda declarada):** reprova só se o IC 95% de base × chave nula não contiver zero; estimativa além de
  ±1% é alerta.
- **GPU sem resposta (correção):** "seis eventos de GPU sem resposta coincidiram com execuções do projeto; a origem ainda
  não foi determinada (código, driver, hardware ou interação)". O evento 141 não identifica causa; houve ocorrência na
  referência e em duas versões de driver.
- **Detector de quadros parados:** processo respondendo e log crescendo não bastam; conferir o avanço dos quadros.
- **Relatório consolidado** pedido, entregue e publicado.

### 30/12 — beta pessoal
- **Beta inicial, Etapa A:** launcher simples em português, pasta portátil para o Celso testar em outro PC, controles
  PS4/PS5/Xbox a partir do fork MIT de *Demon's Souls*, saves e logs isolados, conferência de EBOOT e libsre por SHA-256.
  Não publicar, sem push do ramo `beta-1` e sem release sem autorização. Texto completo em
  [missoes/2026-12-30_beta_inicial.md](../missoes/2026-12-30_beta_inicial.md).

### 31/12
- **CI:** os workflows "Native recomp (PPU)" (33 suítes falham no Linux) e "Windows build" (openal-soft no MSVC) falham
  desde 15/12; tarefa de baixa prioridade.
- **Este repositório** criado como memória organizada do projeto.

---

## Resumo das decisões anteriores (15/10 a 08/12)

- **15/10:** launcher sobre o RPCS3; auditoria do ps3recomp.
- **21/10:** guarda de dados do jogo em todo envio.
- **28/10–01/11:** commit local a cada etapa; envio só às terças ou a pedido; nunca forçar.
- **29/10:** teto de 97% do uso semanal.
- **11/11:** código do Arnaldo pode ser copiado, adaptado e publicado com créditos; o ps3kit não é republicado à parte.
- **17/11:** integrar sem perguntar o que passar em exatidão, estabilidade e desempenho; nunca enviar ao ps3recomp
  original nem à conta do Arnaldo.
- **18/11:** missão de 60 q/s reais, marcos 30 e 45, sem geração de quadros nem contagem dupla.
- **01/12:** commits em nome do Celso, com o Claude como coautor; README e LEIA-ME atualizados a cada envio; não encerrar
  o turno esperando compilação ou medição.

# Texto das ordens principais (15/12 a 29/12/2026)

Versões finais, como foram enviadas à IA local depois da revisão do Celso. Ordens de missão longas estão em
[`docs/missoes/`](../missoes/). A sequência e o contexto de cada uma estão em [DECISOES_E_ORDENS.md](DECISOES_E_ORDENS.md).

Sumário:
1. [15/12 — Frente B e documentação](#1-1512--frente-b-e-documentação)
2. [15/12 — Ajuste dos testes de inicialização](#2-1512--ajuste-dos-testes-de-inicialização)
3. [16/12 — Decisão do Celso: E4 e continuidade](#3-1612--decisão-do-celso-e4-e-continuidade)
4. [22/12 — Objetivo FPS](#4-2212--objetivo-fps)
5. [23/12 — Label 0x51 e C2](#5-2312--label-0x51-e-c2)
6. [26/12 — Revisão do critério de decisão](#6-2612--revisão-do-critério-de-decisão)
7. [28/12 — Benchmark v1.5](#7-2812--benchmark-v15)
8. [28/12 — Operação contínua em segundo plano](#8-2812--operação-contínua-em-segundo-plano)
9. [29/12 — Correção do diagnóstico das travas](#9-2912--correção-do-diagnóstico-das-travas)

---

## 1. 15/12 — Frente B e documentação

```
Continue agora e avance pelas tarefas autorizadas dentro do mesmo turno. Você encerrou pedindo "continue" sem informar um impedimento real. Terminar uma etapa ou entregar um relatório não é motivo para parar: comece a próxima atividade autorizada.

Confira a reserva: se ainda for sua e válida, renove; se estiver livre, adquira; se estiver vencida, use o procedimento normal de tomada, verificando os processos. Não crie outra sessão nem reative o agendamento.

FRENTE B

1. WrEventAck
Mantenha o candidato num ramo separado.
Antes de retirar a trava, confira todos os acessos aos bits de evento e ao estado relacionado. O fato de os bits usarem operações atômicas não basta: verifique a ordenação da memória, a interação com espera e despertar e o risco de perder eventos.
Escreva o argumento de equivalência e prepare testes concorrentes que cubram essas interações, com duas ou mais threads conforme necessário.
Se passar:
- faça uma conferência curta no jogo: inicialização até o menu, carregamento do save da horda e alguns minutos de combate, sem travada, sem erro novo no log e sem defeito visual;
- rode as 200 inicializações, registrando falhas e comparando suas assinaturas com uma base do mesmo build e da mesma configuração, sem o candidato. Se essa base não existir, rode-a também;
- depois faça o A/B pelo protocolo v1.4, na horda e no Gaia/God, com as sondas de instrumentação desligadas nos dois lados.
Não trate ausência de travadas como prova completa de exatidão.

2. Trava global de linha
Enquanto a máquina estiver ocupada, faça apenas leitura, análise e preparação desse segundo candidato, em arquivos separados.
Os ~2% de espera e os 6,3% do perfil não provam disputa de cache nem permitem calcular diretamente o ganho. Primeiro confira o que cada número mede e investigue o custo de adquirir e liberar a trava.
Com a máquina livre, meça esse custo isoladamente e com concorrência representativa do jogo, separando instrumentação de benchmark.
Avalie travas por linha de 128 bytes ou uma tabela de travas por endereço. Se usar tabela, documente as colisões entre endereços. Confira também: operações que abrangem mais de uma linha; ordem de aquisição para evitar deadlock; interação com reservas, invalidações e escritas do host; qualquer estado global que a trava atual também proteja.
Só implemente se houver uma hipótese sustentada pelas medidas. Valide com argumento de exatidão, testes concorrentes, conferência no jogo e estabilidade antes do A/B.

3. Integração
Mantenha os candidatos separados e retiráveis individualmente. Eles podem ser avaliados num pacote de mudanças exatas conforme a regra aprovada, mas a integração ao padrão depende da validação do conjunto e da ausência de regressão relevante nos dois cenários.
Não some ganhos estimados nem interprete contagens de chamadas como porcentagens de aceleração.

DOCUMENTAÇÃO — TRABALHO LEVE
Confira no código a tabela "Ligado por padrão" do ESTADO_ATUAL. Diferencie: padrão interno do executável; valores definidos pelo passo rodar do gow3_build.py; valores vindos do GOW3Native.env; valores definidos explicitamente no ambiente.
Liste todos os setdefault do passo rodar. Confira a precedência e lembre que setdefault não substitui valores já definidos. Verifique e documente as dependências de correção (build com --spu-rz e execução sem SPU_RZ=1; MLAA e execução sem SPU_DMA_PROT_OK=1), sem transformar uma hipótese em afirmação geral.

CONTINUIDADE
Não execute trabalho pesado em paralelo nem altere arquivos usados por uma medição em andamento. Se um candidato falhar ou for neutro, registre a conclusão e siga para o próximo alvo fundamentado. Preserve a versão funcional, mantenha commits locais e inclua a documentação no próximo envio autorizado. Respeite o teto semanal de 97%.
```

## 2. 15/12 — Ajuste dos testes de inicialização

```
AJUSTE DOS TESTES DE INICIALIZAÇÃO

1. Faça primeiro 30 inicializações com o candidato. Todas precisam terminar sem falhas, com os sinais esperados de menu e carregamento. Não conte apenas o processo continuar aberto. Defina esses sinais pelo log e informe se a janela atual os alcança; se não alcançar, use a menor janela que alcance e registre essa duração no protocolo.
2. Se as 30 passarem, avance para o A/B no jogo, mantendo o protocolo v1.4, os dois cenários e os critérios já aprovados.
3. Para mudanças comuns, as 30 inicializações bastam como verificação de abertura, acompanhadas dos demais testes pertinentes.
4. Para mudanças em travas, eventos, DMA ou sincronização, as 30 são apenas a triagem. Se o A/B justificar a integração, complete mais 20, totalizando 50, antes de incorporar ao padrão. Se o candidato for descartado por desempenho, não precisa completar as 50.
5. Qualquer falha exige registrar e investigar a assinatura antes de aprovar. Rode a base no mesmo número de execuções e compare as assinaturas antes de concluir se a falha é nova. Se alterar o código para corrigi-la, reinicie a contagem.
6. Reaproveite inicializações já concluídas somente quando forem do mesmo executável (hash) e da mesma configuração, registrando hash e variáveis de ambiente ativas.

IMPORTANTE: 30/30 significa "nenhuma falha observada nessas 30 execuções", não estabilidade garantida. Uma falha com probabilidade de 1% por inicialização ainda tem cerca de 74% de chance de não aparecer em 30 tentativas.
Esta mudança vale somente para testes de inicialização. Não reduz as rodadas A/B nem substitui testes concorrentes, exatidão, imagem, saves e a série de estabilidade em combate.
```

## 3. 16/12 — Decisão do Celso: E4 e continuidade

```
Autorizo levar a E4/w8 ao A/B oficial, apesar de ela não ter passado na triagem anterior. Registre essa exceção e seu motivo: o tempo por execução da wid 4 mostrou instabilidade excessiva na própria base. Preserve integralmente os resultados anteriores; não os reclassifique como aprovação.

1. E4/W8
- Confira hash, configuração e estado da reserva.
- Faça 30 inicializações como triagem, reaproveitando somente testes válidos do mesmo executável e configuração.
- Se passarem, rode uma série independente v1.4: 16 pares ABBA em cada cenário, contra a base correspondente, sem sondas.
- Antes de começar, registre se a comparação isola a E4 ou inclui outras mudanças.
- Critério de benefício: t ≥ 2,5 em pelo menos um cenário.
- Margem de regressão relevante: qualquer cenário com queda de q/s médio maior que 1%, ou piora do 1% low, do p99 ou do número de quadros ≥ 50 ms maior que 2%, com t ≤ −2,5 na diferença.
- Não acrescente pares depois de olhar o resultado.

2. EXATIDÃO ANTES DA INTEGRAÇÃO
Se o A/B justificar a integração: validação diferencial amostrada nos dois cenários, comparando LS, registradores relevantes e efeitos de DMA, canais e atômicas; mesmas entradas; caminho de referência executado de forma isolada (sem repetir DMAs, atômicas ou despertares na memória compartilhada do jogo); completar 50 inicializações e conferir combate e saves. Qualquer divergência bloqueia a integração até ser explicada e corrigida.

3. PRÓXIMAS TRIAGENS
Quatro pares por cenário, ordem balanceada; q/s pareado como sinal principal; tempo da wid 4 apenas como diagnóstico. Não use a MDD como margem de regressão.

4. NÃO PARAR ENTRE ETAPAS
Uma pergunta com padrão definido não bloqueia o restante: registre a pergunta, aplique o padrão e siga na próxima atividade autorizada.
```

## 4. 22/12 — Objetivo FPS

```
OBJETIVO: FPS. Continue sem parar; não espere nova mensagem minha.

Conclusão de 22/12 que orienta tudo: no combate estável, a thread do PPU tem folga e o quadro é fechado pelo fim da wid 4 na horda e da EDGE no Gaia/God. Só entra na fila o que encurta essas cadeias. Não repita sem hipótese nova o que o histórico já descarta: afinidade e CCD, -march/-mtune/-O3/alocadores/escalonadores, 6 SPUs na instância principal, PGO do PPU, listas EDGE em paralelo.

1. Medir a resolução real do relógio do Windows e o sono efetivo de Sleep(1) com o jogo rodando; registrar todas as esperas que dormem.
2. Corrigir o PS3_WTRACE: ganchos das SPUs (tag de DMA, barreiras, trava de linha, reserva atômica, canais), gravação por janelas escolhidas, laços de espera do jogo marcados como espera.
3. Decompor as cadeias críticas no combate estável: código do job, runtime, DMA (cópia e espera), espera de outra thread e o intervalo entre jobs na mesma cadeia.
4. DMA longo (GETLF/PUTLF): separar cópia de espera; candidato só com argumento de exatidão.
5. PGO: refazer os perfis do runtime e do SPU sobre a referência atual, com combate.
6. Páginas grandes: só hipótese registrada.
```

## 5. 23/12 — Label 0x51 e C2

```
1. LABEL 0x51 — VALIDAÇÃO FOCADA NO MECANISMO
Termine as 180 inicializações normais. Substitua as 900 inicializações por uma série independente de 100+100, alternadas no mesmo exe, com amplificador de 300 µs na linha do receptor e correção desligada/ligada (com a taxa ampliada observada, 60+60 teria ~50% de chance de atingir o critério; 100+100 tem ~92%). Registre antes: assinatura principal; quantidade fixa de tentativas; critério Fisher bilateral p ≤ 0,05 com nenhuma ocorrência do mecanismo no lado corrigido; inconclusivo se houver poucas ocorrências no controle. Não some E1 e E2 à nova série.

2. PROVA DE CORREÇÃO
Capture a sequência causal (registro do receptor, validação da reserva, commit do PUTLLC e valor final) e um teste concorrente que reproduza a perda no caminho antigo e confira a prevenção no corrigido. Revise a relação com a correção prefalta: proteção, remapeamento, validade do acesso, ordem dos locks e espera circular com o tratador de faltas.

3. INTEGRAÇÃO
Depois da validação do mecanismo, série ampliada, 180 inicializações e triagem de desempenho. Documente o alcance: subfamília 1→2. A subfamília 0→1 continua aberta.

4. C2 — A/B OFICIAL AUTORIZADO COMO EXCEÇÃO
Série independente, 16 pares ABBA por cenário, sondas desligadas. Preserve a conclusão da triagem anterior. Mostre intervalos de confiança em relação à margem de −1%; se os dados não distinguirem benefício de regressão relevante, classifique como inconclusivo e mantenha desligada.
```

## 6. 26/12 — Revisão do critério de decisão

```
REVISÃO DO CRITÉRIO DE DECISÃO
Vale para os próximos A/B registrados após esta revisão. Não muda retroativamente resultados nem critérios de séries em andamento. Mantemos 60 pares por cenário.

1. CANDIDATOS DE FPS — métrica principal: q/s reais.
- benefício demonstrado em pelo menos um cenário: IC97,5 da diferença inteiramente acima de zero (correção de Bonferroni);
- não inferioridade nos dois cenários: limite inferior do IC95 da diferença relativa de q/s acima de −1%.
Use diferenças pareadas e registre previamente o método.

2. MÉTRICAS SECUNDÁRIAS — bloqueiam com piora demonstrada além destas margens:
- 1% low: piora quando diminui; margem −2%;
- p99: piora quando aumenta; margem +2%;
- quadros ≥ 50 ms: piora quando aumentam; margem +10% na taxa por minuto.
O bloqueio ocorre quando o IC95 inteiro fica além da margem. Um intervalo largo, sozinho, não bloqueia; registre a incerteza e não o descreva como "ausência de regressão comprovada". Falhas de exatidão, corrupção de imagem, saves ou novos travamentos continuam bloqueando.

3. CANDIDATOS DE FLUIDEZ — métrica principal única (1% low ou taxa de quadros ≥ 50 ms) definida antes; benefício com IC97,5; q/s não inferior a −1% nos dois cenários.

4. C3 em andamento: decidir pelo critério original; análise exploratória da regra nova à parte.
5. C2: avaliar pelos dados existentes se uma série nova tem precisão plausível; não repetir série longa só na esperança de aprovação.
6. Ruído da medição: investigar de onde vem a dispersão por par no Gaia e validar qualquer mudança com A/A.
```

## 7. 28/12 — Benchmark v1.5

```
1. CENÁRIOS: horda e início pesado do Gaia; cópias congeladas dos saves antes dos combates; Novo Jogo só se não houver save adequado.
2. SINAL DE INÍCIO: um único sinal objetivo por cenário (ativação da onda ou evento que inicia o combate), não o primeiro dano. 30 s completos desde o sinal; condições de invalidação registradas antes.
3. DIFICULDADE: alta, preferencialmente Titan confirmado no save; separar dificuldade de janela; calcular 30, 60 e 120 s dos mesmos registros de 120 s.
4. ROTEIRO: controles automáticos, sem roubar foco.
5. REPRODUTIBILIDADE: saves originais preservados; mesma cópia restaurada antes de cada rodada; hash, dificuldade, roteiro, sinal e cache registrados.
6. VALIDAÇÃO: A/A com 30 pares fixos por cenário. Escolha por cenário, na ordem 30 s → 60 s → 120 s, congelada antes de qualquer candidato. Adoção: estimativa da razão MDD(janela)/MDD(120 s) ≤ 1,25 e aprovação na validação de sensibilidade (atraso artificial desligável, fora de locks, calibrado para efeito ~1,5–2× a MDD, com controle nulo; efeito medido, não presumido). IC95 por bootstrap pareado apresentado como incerteza; limite superior acima de 1,25 não reprova sozinho. Decisão prática que aceita incerteza; não declarar demonstrado que a perda máxima é de 25%.
7. SÉRIE HISTÓRICA: nova versão do benchmark; não comparar com as janelas antigas de 120 s.
8. ESTABILIDADE: boots já concluídos não precisam ser repetidos por causa do roteiro.
```

## 8. 28/12 — Operação contínua em segundo plano

```
Autorizo continuar as tarefas enquanto uso o computador, inclusive builds, testes funcionais e medições. Não espere automaticamente "máquina livre".
1. Não interferir: uma tarefa pesada por vez, prioridade normal, sem roubar foco, mover o mouse ou enviar teclas ao Windows.
2. Medições durante o uso: critérios de validade por interferência técnica, registrados antes (ab_bench.valido, GPU, disco, memória). Nada de capturar teclas, textos, conteúdo da tela ou detalhes de outros programas.
3. Pares inválidos: o par inteiro sai da análise de desempenho, com logs e motivo preservados; falhas funcionais continuam no relatório de estabilidade. Limite de tentativas: até 1,5 vez o número de pares válidos (45 para 30; 90 para 60). Par reposto repete a ordem do par descartado (AB ou BA) e entra no fim da série. Atingido o limite, a série é registrada como incompleta.
4. Validade: informar descartes, exposição à interferência, dispersão e IC. Interferência que impeça decisão = inconclusivo, sem repetir só para buscar aprovação.
5. v1.5: A/A com 30 pares válidos; regra de adoção autorizada sem o veto de 1,6.
6. Continuidade: terminar uma etapa não exige "continue".
```

## 9. 29/12 — Correção do diagnóstico das travas

```
1. CORRIGIR A CONCLUSÃO: "Seis eventos de GPU sem resposta coincidiram com execuções do projeto. A origem ainda não foi determinada: pode envolver código, driver, hardware ou interação entre eles." O LiveKernelEvent 141 não identifica a causa.
2. COMPARAR AS OCORRÊNCIAS: tabela com data, executável, configuração, cenário, braço, último quadro, horário do evento, código de saída, versão do driver e evidências; incluir o evento de 22/09; exposição por configuração e por driver, em tempo, sem varrer logs grandes durante medições; taxas parciais quando os registros estiverem incompletos.
3. C3 E EDGE EM 4 SPUs: a ocorrência na referência elimina "exclusiva do C3", mas não inocenta candidatos. Medição da EDGE continua autorizada.
4. DETECÇÃO DE TRAVAMENTO: processo respondendo e log crescendo não bastam; conferir o avanço dos quadros e preservar evidências sem capturar o trabalho do usuário.
5. OUTRAS FALHAS: catalogar a tentativa do save Titan de 28/12.
6. SENSIBILIDADE: 30 trios válidos, no máximo 45 tentativas; sem prolongar.
7. SEGUIR: decidir a janela, triagem da EDGE em 4 SPUs nos dois cenários, A/B se justificado; conferir o marco pré-beta com cópias de trabalho dos saves.
```

# Protocolo vigente de medição, decisão e estabilidade (31/12/2026)

Consolida as regras em vigor. A origem de cada uma, com data, está em
[DECISOES_E_ORDENS](../decisoes/DECISOES_E_ORDENS.md); os resultados estão em [MEDICOES](MEDICOES.md) e
[VALIDACAO](VALIDACAO.md).

## 1. Como medir

| Item | Regra |
|---|---|
| Máquina de referência | Ryzen 9 5950X + Radeon RX 9070 XT. Outras máquinas só como validação secundária |
| Métrica | quadros reais por segundo (q/s), 1% low (1000 / média do 1% mais lento), p99, quadros ≥ 50 ms (contagem bruta, duração e taxa por minuto), relógio QPC |
| Cenários | horda de Gaia (save congelado) e início de Gaia, sempre os dois, analisados separadamente; nunca comparar entre cenários |
| Protocolo v1.4 (vigente até a decisão da v1.5) | janela do início dos ataques até +120 s, sem descarte; cache de shaders quente com hash conferido; ABBA |
| Benchmark v1.5 (candidato) | sinal objetivo de início; janela escolhida por cenário na ordem 30 → 60 → 120 s pela A/A de 30 pares e pela validação de sensibilidade; escolha congelada antes de candidatos. Nova série: não comparar com a v1.4 |
| Instrumentação | sondas e rastros nunca nas séries A/B; `GOW3_PROF` não mede espera em travas (usar sonda TSC) |
| Prova de configuração | o log registra as chaves ativas; base e candidato no mesmo executável quando possível |

## 2. Etapas de um candidato

1. Hipótese, critério e cobertura registrados **antes** de medir.
2. Exatidão: argumento escrito; teste concorrente quando há sincronização; reprodução ou sombra quando couber.
3. Inicializações: 30 com sinais de menu e carregamento. Mudanças em travas, eventos, DMA ou sincronização: +20 (total 50)
   antes de integrar, se o A/B justificar.
4. Triagem: 4 pares por cenário (8 na EDGE em 4 SPUs), q/s pareado como sinal principal. Abre o A/B se a média for
   favorável em pelo menos um cenário, sem sinal relevante de piora no outro. Resultado conflitante ou incerto exige
   análise da causa antes de uma série longa.
5. A/B oficial: **60 pares por cenário**, número fixado antes, sem prolongar depois de ver o resultado.
6. Estabilidade em combate e saves; integração com chave para desligar.

## 3. Critério de decisão (revisão de 26/12)

**Candidatos de FPS** — métrica principal q/s:
- benefício: IC 97,5% da diferença inteiramente acima de zero em pelo menos um cenário (Bonferroni);
- não inferioridade: limite inferior do IC 95% da diferença relativa acima de −1% nos dois cenários.

**Métricas secundárias** — bloqueiam só com piora demonstrada (IC 95% inteiro além da margem):

| Métrica | Piora quando | Margem |
|---|---|---|
| 1% low | diminui | −2% |
| p99 | aumenta | +2% |
| quadros ≥ 50 ms | aumentam | +10% na taxa por minuto |

**Candidatos de fluidez** — uma métrica principal (1% low ou taxa de quadros ≥ 50 ms) escolhida antes; benefício com IC
97,5%; q/s não inferior a −1% nos dois cenários.

Regras gerais:
- Intervalo largo, sozinho, não bloqueia; registrar a incerteza, sem chamar de "ausência de regressão comprovada".
- Não usar critério alternativo escolhido depois do resultado. A MDD descreve a sensibilidade, não a margem de piora.
- Inconclusivo não é "igual". Ganhos de datas ou protocolos diferentes não se somam.
- Exceções autorizadas pelo Celso ficam registradas com o motivo, sem reclassificar resultados anteriores.

## 4. Controle nulo e sensibilidade

- Toda bateria de sensibilidade leva uma chave nula.
- Base × chave nula reprova só se o IC 95% não contiver zero; estimativa além de ±1% é alerta.
- Atraso artificial: desligável, fora de locks, tamanho calibrado antes; o efeito no quadro é medido, não presumido.

## 5. Estabilidade

- Assinatura conhecida não descarta um candidato sozinha nem pode ser ignorada. Assinatura igual não prova causa igual.
- Comparar base e candidato na mesma configuração; mostrar falhas/tentativas, tempo de exposição e IC; não misturar taxas
  de versões ou configurações diferentes.
- Ocorrência nova ou desconhecida suspende a integração até ser investigada.
- Interrupção operacional de um candidato: 2 falhas da mesma assinatura ou 3 no total; corrupção ou divergência funcional
  atribuível à chave interrompe na primeira.
- Processo respondendo e log crescendo não bastam: conferir o avanço dos quadros.
- Falha rara: "0 em n" deixa a taxa abaixo de ~3/n (regra do três). Para falhas muito raras, validar o mecanismo (série
  ampliada com Fisher, reprodução causal) em vez de contar inicializações.

## 6. Operação

- Trabalho contínuo, inclusive medições, com o PC em uso, em segundo plano e sem roubar foco.
- Validade por interferência técnica registrada antes (CPU externa, GPU, disco, memória livre, cobertura do medidor); par
  inválido sai inteiro da análise; tentativas até 1,5× os pares válidos; par reposto repete a ordem e vai para o fim.
- Reserva oficial com supervisor; uma tarefa pesada por vez; teto de 97% do uso semanal; PAUSA só do Celso.
- Envio semanal às terças aos dois repositórios, com a guarda de dados, sem force push.

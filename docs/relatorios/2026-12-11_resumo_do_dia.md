# God of War III nativo — resumo do dia 11/12/2026

Resumo do que foi feito hoje: na sessão principal, nas retomadas automáticas (que rodam a cada hora) e nas
decisões do Celso. Detalhes completos em `RELATORIO_11dez.md`, `fila.md` e no `HISTORICO.md` do GOWPS3.

Todas as medidas são em quadros reais por segundo (q/s), com cache de shaders quente e protocolo v1.4: janela do
início dos ataques até 120 s depois, sem descarte, e pares em ordem ABBA. O critério de ganho é t ≥ 2,5.

---

## 1. Madrugada e manhã: fim do plano até 11/12 (Celso ausente)

### Itens do plano, todos concluídos

| Item | Resultado |
|---|---|
| A/A em Gaia/Titan (aa5t) | −0,18 q/s (t −0,40): nenhuma diferença sistemática nas condições testadas (isso não prova ausência de viés) |
| Peso Titan × God | Titan +0,57 (t 1,68): igual dentro da resolução |
| Janela de 60 s | Reprovada (menor diferença detectável pior que o limite); fica a de 120 s |
| Reserva | Passagem automática de bloco às 8 h, sem janela e sem perder rodadas (instalada e testada) |
| Analógico no PAD_FILE | Aprovado; os roteiros só de botões continuam iguais |
| Item 5(a), sk3 sozinho | Horda +0,10 (t 0,30), Gaia +0,32 (t 0,82): sem ganho |
| Item 5(b), pacote sk3 + runtime AVX2 | Horda −0,44 (t −1,48), Gaia −0,12 (t −0,33): sem ganho |

### Trecho pesado de Gaia (primeiros 30 s do combate, ~36 q/s contra ~39 no resto)
- Sensibilidade por workload: a wid 6 não pesa; a wid 7 derruba tudo por igual.
- Teste de atraso proposital: com +3 ms por quadro na thread principal do PPU, o trecho cai de 35,8 para 32,6 q/s
  (t −6,95), que é a queda inteira de um caminho crítico. No RSX, o resultado ficou inconclusivo por artefato da sonda.
- Perfil do PPU: três funções do jogo crescem no início do combate (func_00293A88, 00293BF0 e 00247E5C), de ~0,45
  para ~2,1 ms por quadro, quase toda a diferença.
- A redução das compilações indica que shaders não explicam sozinhos o trecho pesado, mas ainda não identifica qual
  parte do jogo limita esses segundos.

### Candidato novo: vperm por PSHUFB
- O tradutor gerava cada `vperm` do VMX como laço de 16 bytes; a forma nova usa duas PSHUFB e uma seleção.
- Exatidão: 4 milhões de casos de teste com resultado idêntico.
- Série vp, est10 × evp, 16 pares (07h13–11h04):

| Cenário | Média (q/s) | Diferença (t) | 1% low | p99 (ms) | ≥ 50 ms por rodada |
|---|---|---|---|---|---|
| Horda | 38,24 → 39,12 | +0,88 (2,30) | 16,5 → 17,2 (t 3,13) | 39,9 → 39,2 | 18,2 → 16,4 |
| Gaia/Titan | 38,67 → 38,74 | +0,07 (0,18) | 23,9 → 23,6 | 36,7 → 36,8 | 5,8 → 6,0 |

- Sem ganho pelo critério, então não foi adotado.
- O `RELATORIO_11dez.md` foi entregue às 11h05.

### Campanha, bloco 1
- 189 linhas de analógico aceitas.
- Kratos ficou preso numa grade da Tumba de Ares.

## 2. Tarde: retomadas automáticas (sem o Celso)

- **As três funções do PPU:** são a colisão contra a malha do cenário. A func_00247E5C seleciona os triângulos
  próximos de cada objeto, e as outras duas testam esses triângulos. No início do combate entram vários inimigos, por
  isso há mais triângulos por quadro. É trabalho do próprio jogo, não defeito do tradutor.
- **Teste sintético dessas funções**, com resultado idêntico:
  - o vperm por PSHUFB corta 55% do tempo;
  - o "formato E", com os vetores em registradores do PC, corta ~82%. Ficou abaixo do limiar fixado antes (3× sobre
    o PSHUFB) e não seguiu para o jogo.
- **52A4 encerrado sem teste:** o build atual já faz o mesmo que o núcleo estudado.
- **Campanha, bloco 2:** Kratos chegou à mesma grade da Tumba e ficou nela até o fim.

## 3. Tarde: decisões do Celso

| Pergunta | Decisão |
|---|---|
| Gaia principal | **God** (o Titan pesou igual) |
| Janela de 60 s | Fica como está: 120 s, 16 pares |
| Duração da horda | **170 s** (a janela termina por volta dos 159 s) |
| Melhorias pequenas e exatas | **Pacote por acúmulo** autorizado, com as condições abaixo |
| Campanha | Encerrada por enquanto. Pendência: "progressão bloqueada na grade da Tumba de Ares, causa ainda não determinada" |
| Grade da Tumba | Reaberta como frente A, com a frente B (desempenho) em paralelo |

### Condições do pacote por acúmulo
- **Exatidão:** nos testes sintéticos e nas capturas reais, com modo sombra quando couber.
- **Sem regressão relevante:** em desempenho, regularidade, imagem, estabilidade ou saves.
- **Cada mudança separada:** cada uma pode ser retirada sozinha.
- **Medida final:** o pacote fica num ramo experimental até um único A/B contra o padrão, horda + Gaia/God, com o
  critério fixado antes da série. Não se somam ganhos individuais: o conjunto é que precisa ser medido.
- **Resultado inconclusivo:** o pacote fica desligado e o trabalho passa a alvos maiores.

### Aplicado na hora
- `ab_dois.sh` usa o Gaia em God por padrão; a horda roda 170 s; o Gaia, 200 s.
- O `ab_bench.py` invalida o par se alguma janela ficar abaixo de 118 s. As séries do vperm foram reanalisadas com
  essa regra: todas as janelas deram 120 s.

## 4. Envio aos repositórios (pedido do Celso)

| Repositório | Antes → depois | O que foi |
|---|---|---|
| GOWPS3, native-recomp | 223a9b2 → ed77353 | 18 commits: HISTORICO, README, LEIA-ME, patches do ps3recomp com o analógico, patch experimental do vperm (fora do build), `--runtime-opt` do gow3_build.py |
| GOWPS3, main | a07776c → c2daf25 | README espelhado |
| Compartilhado (novo), main | ee9f328 → 68455f4 | Mesclagem sem conflito; os workflows seguem só com gatilho manual |

- O ps3recomp não foi enviado ao origin dele (sp00nznet); o ramo local roteiro avançou para incluir o analógico.
- A guarda contra dados do jogo passou em todos os envios.
- Os scripts de medida continuam locais, porque citam endereços de memória do jogo.

## 5. Frente A: grade da Tumba de Ares (preparada, ainda não rodada)

- **Onde é:** a grade fica logo depois do altar de save "Tomb of Ares". Os quatro saves da Tumba (13–16 min de jogo,
  um por dificuldade) estão nesse ponto.
- **O que o jogo pede:** pelo guia de referência (gamepressure, Monte Olimpo), ela abre "quickly pressing Circle",
  isto é, apertando Círculo rapidamente.
- **Hipótese H1 (falha do roteiro):** o guia antigo apertava Círculo uma única vez, e Kratos nunca ficou sobre o ponto
  brilhante da base da grade. Nada indica, até agora, defeito do port.
- **Preparado, em arquivos novos:**
  - `scripts_locais/tumba_grade.ps1`: reconhece a grade pela tela. Em 7 posições laterais, dá 36 toques de Círculo
    em cada (um a cada 120 ms, com o botão solto entre eles), com capturas.
  - `scripts_locais/tumba.sh`: o lançador. Usa só a cópia dos saves; os originais ficam intactos.
- **Próximo:** a rodada tg1 (`tumba.sh epad 420 tg1`, ~8 min) entra na fila exclusiva quando a máquina estiver livre,
  pela reserva.
- **Se a grade abrir:** recarregar, passar, chegar ao próximo checkpoint, fechar o executável, reabrir e conferir o save.
- **Se não abrir:** ver nas capturas se aparece o ícone de Círculo, para separar posição de requisito anterior. Só
  depois disso, o RPCS3.

## 6. Situação no fim do dia

- **Padrão de desempenho:** continua o est10 (sk2), ~38,5–39 q/s reais nas duas cenas de Gaia.
- **Frente B (desempenho):** pacote exato (vperm-sse e formato E, que ainda precisam de sombra e captura real),
  depois alvos maiores no PPU (colisão), EDGE e ModelServerPrep.
- **Coordenação:** uma única reserva, hoje com a retomada agendada; uma tarefa pesada por vez.
- **Uso semanal:** 64% (teto de 97%). O próximo envio regular é na terça, 15/12.
- **Pendências do Celso:** uma das retomadas automáticas ficou parada esperando aprovação de permissão. Os PRs
  #1 e #2 do Arnaldo continuam com ele.

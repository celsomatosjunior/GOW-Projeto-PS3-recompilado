# Tabela de estabilidade: GPU sem resposta e outras saídas (aberta em 29/12/2026)

> **Conclusão vigente (correção do Celso, 29/12):** seis eventos de GPU sem resposta coincidiram com execuções do projeto.
> A origem ainda não foi determinada: pode envolver código, driver, hardware ou interação entre eles.

O LiveKernelEvent 141 registra um motor da GPU sem resposta; **não identifica a causa**. Assinaturas semelhantes servem para
agrupar ocorrências na investigação; **não demonstram um mecanismo comum**.

## 1. Ocorrências com evento 141

| # | Rodada | Exe (sha256) | Configuração e braço | Cenário | Último quadro (log) | Evento 141: ocorrência | Código de saída | Driver de vídeo |
|---|---|---|---|---|---|---|---|---|
| 0 | fora do projeto | sem registro | sem registro | sem registro | — | 22/09 16:11:06 (e dois eventos de outro tipo às 16:11:04) | — | 32.0.31041.1004 |
| 1 | `cyA_var_7` | **sem registro** na rodada; pelo rótulo, provável exe_cyA (arquivo atual e7542116) | candidato do A/B `cyA` | roteiro antigo de combate, 330 s | nº 68.842, ~17:17:29 | 01/12 17:17:29 | sem registro | 32.0.32029.2010 |
| 2 | `spgb_base_8` | exe_rpg pela cadeia (arquivo atual 9513749028e0); hash na rodada: sem registro | **base** do A/B `spgb` | roteiro antigo de combate, 330 s | nº 72.696, ~17:13:19 | 07/12 17:13:20 | sem registro | 32.0.32029.2010 |
| 3 | `d3` | **sem registro** | rodada avulsa com capturas | sem registro | nº 78.102, ~11:03:02 | 09/12 11:03:06 | sem registro | 32.0.32029.2010 |
| 4 | `c3n2g_v13` | exe_c3f (308b5f11dbd69592) | **candidato** C3 (`PS3_SPU_LL_FAIXAS=64`) | início de Gaia | nº 48.784, 26/12 08:27:16 | 26/12 08:27:24 | sem registro | 32.0.32031.5009 |
| 5 | `e2th2A` | exe_e2c (8a608ee484b590d0) | **candidato** EDGE em 4 SPUs | horda | nº 72.582, 28/12 15:10:36 | 28/12 15:10:42 | sem registro (o processo saiu sozinho) | 32.0.32031.5009 |
| 6 | `svh_a18` | exe_sens (795cff49f6e25b8c) | sensibilidade, **braço do atraso** (1800 µs); sem C3 e sem EDGE em 4 SPUs | horda | nº 9.646, 29/12 12:27:33 | 29/12 12:27:42 | encerrado pelo script aos 180 s | 32.0.32031.5009 |

Precisão: nas ocorrências 1 a 3 a hora do último quadro é calculada (1ª amostra do medidor + tempo do `[flip]`), com erro de
alguns segundos. Nas 4 a 6 vem do relógio do próprio log. O número do quadro inclui os do menu.

**Horários do Windows.** "Ocorrência" = criação da pasta do relatório, que bate no minuto com o nome do despejo
(`WATCHDOG-AAAAMMDD-HHMM`). O evento 1001 no visualizador é outra coisa: o Windows reenvia os antigos a cada tentativa.
Os seis relatórios (e os de setembro) têm reenvio até 29/12 12:27:42; o de 22/09 aparece 260 vezes desde 30/11.

**Evidências**

| # | No log do jogo | Outras |
|---|---|---|
| 1, 2, 3 | espera do Vulkan estourada → aviso de 20 s sem quadros → SPUs paradas por transferência repetida | log e medidor; capturas só na 3 |
| 4 | a mesma sequência | log, medidor, ambiente |
| 5 | **sequência diferente**: quadros normais, um "superfície desatualizada" do Vulkan e o log termina; sem aviso de espera, de parada ou de fechamento da janela | log, medidor, ambiente, capturas; sem relatório de falha do jogo no Windows |
| 6 | a mesma sequência das 1 a 4 | log, medidor, ambiente, `logs/falha_svh_a18/` |

O código do agrupamento no nome da pasta do Windows é o mesmo em 22/09 e 01/12 (`ee7b4124…`) e outro, igual entre si, nas
cinco seguintes (`d5a5bdff…`). O significado da diferença não foi levantado; não é prova de causa.

**22/09 (antes do projeto).** Sabe-se só: três eventos em 2 s (16:11:04 a 16:11:06), um deles 141; driver 32.0.31041.1004
(instalado em 25/08, trocado em 21/10). Programa em uso: **sem registro** (o histórico de confiabilidade e o log de
aplicativos começam em 29 e 30/11; o conteúdo dos relatórios exige administrador). No mesmo dia houve falhas de outro
aplicativo às 14:31 e 15:11, sem ligação demonstrada.

## 2. Driver de vídeo

Fonte: registro de instalação do Windows (`setupapi`), só leitura.

| Instalado em | Versão | Pacote AMD | Vale para |
|---|---|---|---|
| 25/08 07:28 | 32.0.31041.1004 | 26.8.1 | evento de 22/09 |
| 21/10 08:44 | 32.0.32015.7029 | 26.10.1 | — |
| 19/11 10:00 | 32.0.32029.2010 | 26.11.2 | ocorrências 1 a 3 |
| **17/12 04:02** | 32.0.32031.5009 | 26.12.1 | ocorrências 4 a 6; atual |

Desde 01/12 houve **uma** atualização (17/12). Houve ocorrências nas duas versões.

## 3. Exposição e taxas (PARCIAIS)

Tempo ativo = amostras do medidor com o jogo aberto, de 01/12 até 29/12 ~13h42. Fonte: 4.635 rodadas (`exposicao.tsv`). Ficam de fora
108 rodadas com log e sem medidor, sessões avulsas e nomes reaproveitados. Algumas rodadas tiveram dois
medidores ao mesmo tempo: sem a repetição, o total é ~257 h, contra as 265 h somadas na tabela. Intervalos exatos de Poisson, 95%.

| Recorte | Rodadas | Horas | Duração mediana | Eventos | Por 100 h [IC 95%] |
|---|---|---|---|---|---|
| Total | 4.635 | 265 | — | 6 | 2,3 [0,8; 4,9] |
| Driver 32029.2010 (até 17/12 04:02) | 2.453 | 154 | 207 s | 3 | 1,9 [0,4; 5,7] |
| Driver 32031.5009 (desde então) | 2.182 | 111 | 182 s | 3 | 2,7 [0,6; 7,9] |
| Antes de existirem C3 e EDGE em 4 SPUs (até 24/12) | 3.347 | 203 | 186 s | 3 | 1,5 [0,3; 4,3] |
| Desde 25/12, sem C3, C3a, EDGE em 4 SPUs nem atraso | 822 | 39,6 | 182 s | 0 | 0 [0; 9,3] |
| C3a | 162 | 7,7 | 170 s | 0 | 0 [0; 48] |
| **C3** | 160 | 7,6 | 170 s | 1 | 13 [0,3; 73] |
| **EDGE em 4 SPUs** | 84 | 4,2 | 184 s | 1 | 24 [0,6; 131] |
| Braço do atraso da sensibilidade | 52 | 2,5 | 174 s | 1 | 40 [1,0; 223] |

(8 rodadas, 0,4 h, com configuração sem registro.)

**Leitura**
- O driver não separa as ocorrências: 3 e 3, com intervalos muito largos.
- Os valores do C3, da EDGE e do atraso são **mais altos** que os do resto, mas cada um tem uma única ocorrência. Os intervalos
  se cruzam com os demais, o que **não** mostra que as taxas são iguais.
- A ocorrência na referência (nº 2) elimina "exclusiva do C3". **Não** inocenta o C3 nem a EDGE.
- As rodadas têm durações e cargas diferentes; por isso a unidade é a hora de jogo, e mesmo assim a comparação é só
  indicativa. Não será aberta série longa apenas para contar falhas.

## 4. Saídas e paradas sem evento 141

| Data | Rodada | Exe e configuração | O que houve | Estado |
|---|---|---|---|---|
| 28/12 11:24:05 e 11:46:12 | marco, aberto e fechado | exe do marco (d2cdd852) | violação de acesso ao **fechar a janela** (falha registrada pelo Windows, ponto de leitura da FIFO do RSX) | defeito conhecido do encerramento; não afeta saves |
| 28/12 15:18 a 15:20 | `e2th3A` | exe_e2c, EDGE em 4 SPUs | não saiu do menu; quadros avançando; SPUs paradas por transferência repetida | **sem causa**, com pista nova (abaixo); investigação própria, separada da nº 5 |
| 28/12 19:31 a 19:35 | `ti1` (gerar save Titan) | exe_PADRAO_24dez (d2cdd852), chaves do marco, Novo Jogo | código 0xC0000005 aos 218 s | **explicada quanto à saída**, ver abaixo |

### ti1, a tentativa do save Titan
- **Medido:** aos 213,3 s o log registra `[quit] requested (window closed)`: a janela do jogo recebeu um pedido de
  fechamento. O jogo não encerrou sozinho nos 3 s de espera e o programa o finalizou. Só **depois** disso vêm as 6 falhas de
  escrita, com código 0xC0000005.
- **Comparação:** a sequência é a mesma das seis conferências do marco fechadas de propósito em 28/12 (mc1 a mc3c: 6 a 8 falhas,
  no mesmo ponto do código). É o defeito já conhecido do encerramento: threads do PS3 ainda rodando enquanto a memória é
  desfeita.
- **Medido:** a partida **não tinha começado**. A vida nunca ficou válida, ao longo de toda a rodada, e os quadros corriam a milhares por segundo,
  como no menu. Por isso não houve autosave.
- **Por que não começou (lido no código):** o guia procura um processo chamado `GOW3Native`, e a tentativa abriu
  `exe_PADRAO_24dez.exe`. O guia nunca achou a janela e não apertou nenhuma tecla. Erro do roteiro, meu, não do jogo.
- **Conclusão:** não foi queda em combate nem GPU sem resposta. **Sem registro:** quem ou o que fechou a janela.
- O save Titan segue pendente por ordem do Celso. Antes de tentar de novo: abrir com o nome `GOW3Native.exe` e só seguir
  depois de o guia confirmar que saiu do menu.

### Pista nova para a parada no menu (`e2th3A`)
- **Medido:** o `ti1`, **sem** a EDGE em 4 SPUs, também teve SPUs paradas por "256 transferências idênticas" no menu: 4 vezes, a
  1ª aos 45 s. Na `e2th3A` começou aos 32 s.
- **Medido:** as duas rodadas têm o mesmo quadro de fundo. O guia não agiu e o jogo ficou no menu a ~5.000 quadros por
  segundo o tempo todo. No controle de 28/12 (`e2n`, 0 em 6), as duas rodadas conferidas tinham menu bem mais lento. Os endereços das transferências
  diferem entre as duas.
- **Inferência:** a parada de SPU pode vir de ficar no menu acelerado, com a janela minimizada, e não da chave da EDGE.
- **Não demonstrado:** isso, nem por que o guia não agiu na `e2th3A` (ali o nome do processo estava certo).
- **Teste barato:** mesmo exe, janela minimizada, sem guia, com e sem a chave, 4 rodadas de ~2 min, depois da sensibilidade.

## 5. Detector de quadros parados

`quadros.py` (regras e conferência de logs), `vigia_quadros.py` (ao vivo) e `teste_vigia.py` (reprodução sem abrir o jogo).
- **Regra:** em combate, 5 s sem quadro novo = parada. Fora dele (carregamento, menu), 60 s. Mais de 90 s sem chegar ao
  combate, com quadros avançando, é registrado à parte.
- **Distingue:** pausa (os quadros continuam), carregamento, fechamento pela janela (`[quit]`), encerramento no prazo e saída
  sozinha (antes do prazo e sem `[quit]`).
- **Ao detectar, guarda:** PID, caminho e SHA-256 do exe, último quadro e horários, cópia do log, captura **só da janela do
  jogo**, código de saída, eventos do Windows. Não encerra nem altera o jogo.
- **Validação com registros:** as 4 rodadas ruins com contador e o `ti1` foram classificados certo; a `cyA_var_7`, sem contador de quadros, é apontada
  pelo aviso de 20 s. Em 28 rodadas boas, 0 alarme falso; maior intervalo de 0,40 s em combate e 0,32 s fora.
- **Limitações:** imagem congelada com quadros avançando não é percebida; ainda não rodou com o jogo aberto, o que
  acontece na primeira rodada da triagem da EDGE, igual nos dois lados.

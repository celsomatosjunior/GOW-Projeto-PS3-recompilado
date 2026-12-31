# God of War III nativo no PC — relatório completo do projeto (15/10 a 11/12/2026)

Escrito em 11/12/2026 à noite a partir do histórico do GOWPS3 (375 commits no native-recomp), do HISTORICO/LEIA-ME,
do README, do fila.md, do ps3kit_integrado.md e das notas de memória do projeto. Todos os q/s são quadros REAIS por
segundo, medidos num Ryzen 9 5950X + RX 9070 XT.

---

## 1. O que é o projeto

O objetivo é rodar o God of War III do PS3 nativamente no PC: o código do jogo é traduzido para C/C++ e compilado
para x86, sem emular a CPU do PS3. São duas metades:

- **PPU** (o processador principal do PS3): o EBOOT é traduzido por função pelo ps3recomp.
- **SPU** (os 6 coprocessadores): os programas de job do jogo (listas Wws/SPURS, geometria EDGE, MLAA, etc.) também
  são traduzidos. As funções mais quentes ganharam versões nativas escritas à mão.
- **Gráficos**: primeiro um renderizador próprio ("live draw"); desde 11/11, a ponte do RSX do RPCS3 (código do
  ps3kit do Arnaldo, GPL-2.0).

Meta do Celso (desde 18/11): **60 q/s reais estáveis**, com marcos de 30 e 45, preservando imagem, lógica, áudio,
controles, saves e progressão. Nada de geração de quadros, contagem dupla ou cena leve como prova.

Repositórios: GOWPS3 (ramo de trabalho `native-recomp`, espelho em `main` e no repositório compartilhado `novo`), e o
ps3recomp, que só vai como **patches** dentro do GOWPS3 (nunca ao origin do sp00nznet). Nada do jogo nem do firmware
vai para repositório (EBOOT, ELF, libsre, saves, código traduzido); `check_no_game_data.py` antes de cada commit.

---

## 2. Linha do tempo

### Fase 0 — lançador e análise (15/10 a 27/10)
- 15/10: auditoria técnica e protótipo de um lançador `GOW3_PS3_PC.exe` com o RPCS3 embutido, com CI no GitHub
  Actions. No mesmo dia começou o ramo `native-recomp`: auditoria do ps3recomp, teste diferencial de funções PPU e
  análise do EBOOT.
- 15–27/10: o "GOW3_Native_Analyzer" (versões 0.2 a 0.6) recompila funções do EBOOT e compara com uma referência
  (Unicorn), usando o EBOOT.ELF gerado pelo RPCS3 do próprio usuário.

### Fase 1 — o jogo abre (28/10 a 04/11)
- 28/10: **primeira execução no PC**; tela de boot completa como no RPCS3.
- 29/10: primeira imagem depois do logo, abertura com a narração em português, menu, e a **fase do Poseidon com
  imagem** (versão gow3-fase-v1). Módulos de job SPU traduzidos (`--spu-jobs`).
- 02–04/11: registradores SPU em variáveis locais, float aproximado, retorno direto do policy module. Fase a
  ~13–19 q/s no contador da época (que depois se descobriu contar em dobro; ver §4.1).

### Fase 2 — EDGE nativo, ponte do RSX e executor Wws (05/11 a 17/11)
- 05/11: primeiros núcleos EDGE nativos (skinning 0x10E20, normalização 0xDD50, iluminação 0x9040, normais 0xC168),
  exatos no modo sombra: −6,4% por job.
- 06–08/11: dcbz coerente (a travada rara de boot sumiu: 0/160); versão v21 estável 15 min.
- **11/11: correção da métrica** (§4.1): eram ~10 q/s reais, não 19. O RPCS3 fazia ~21–23 na mesma luta.
- 11/11: autorização para reusar o código do Arnaldo (ps3kit, ascension) com créditos. Gravação e reprodução de
  jobs SPU (SPU_JOBCAP/JOBREPLAY) para medir mudanças sem rodar o jogo.
- 12–13/11: **executor Wws próprio** em C (−16% por job EDGE) e **ponte do RSX do RPCS3** ligada por padrão.
- 13–15/11: ramo do tradutor SPU (recarga, fusão da folha 912f:4C48 com −11,7% por job na lista 4).
- 15–17/11: caçada da **travada 0x51** (§4.2) e do **desync da FIFO** (§4.3); integração `integra-17nov`.
- 17/11: ~13 q/s reais (primeira linha da tabela de evolução).

### Fase 3 — Missão 60 q/s, ganhos estruturais (18/11 a 08/12)
- 18–20/11: coerência por índice, proteção de página dos módulos (prot-ovl), cache negativa de despacho,
  arredondamento como a SPU (RZ). Perfil ficou "plano": cada melhoria pequena dava 1–2%.
- 21–23/11: **"caminho direto" da geometria EDGE** (formatos 12 B e 03 18 nativos, conferidos byte a byte em dezenas
  de milhares de registros): ~15,7 q/s.
- **25/11: listas EDGE em até 3 SPUs** (+4,2 q/s, ~19). Antes travava em ~10% dos boots; a causa era uma corrida na
  primeira chamada dos núcleos nativos (§4.4), corrigida.
- 26/11: registradores do PPU em variáveis locais (rl58): ~19,7.
- 26–30/11: **4 dias parados**: a retomada agendada travava pedindo permissão (§4.8).
- **02/12: MLAA** (§4.5): os DMAs do antisserrilhado eram todos descartados; com a correção, ~22,3. No mesmo dia,
  RenderJobs/BatchJobList em 2 SPUs e fusão de laços: ~24,2.
- 03/12: AVX2/FMA no PPU traduzido (~27,7), sementes de desvios indiretos (~28,3), entrada enxuta do desvio (~28,9).
- 04/12: **módulo PIC da BatchJobList** (rodava todo no interpretador) traduzido: ~31.
- 06–07/12: SPURS "Little" com 2 SPUs (~33), VMX do PPU em SSE + RenderJobs em 3 SPUs (~34), PGO do runtime (~35,5).
- 08/12: skinning EDGE novo (exe_sk2): ~35,7. **Do ~10 real de 11/11 a ~35,7: cerca de 3,5x.**

### Fase 4 — medição confiável (09/12 a 11/12)
O Celso parou a corrida de ganhos pequenos porque eles estavam abaixo do ruído. Desde então:
- 09/12: **benchmark congelado** da horda de Gaia (save fixo, restaurado por hash antes de cada rodada; roteiro com
  guarda, ataques e giro; sinais de vida na memória). Protocolo v1.3, A/A para medir o ruído.
- 09/12: **reserva da tarefa** (§4.9): uma só sessão mexe na máquina por vez.
- 10/12: protocolo v1.4 (§3), dois cenários (horda e início de Gaia), cache de shaders quente, A/As.
- 10–11/12: item 5 = sk3 e o pacote sk3+rav **sem ganho demonstrado**; o padrão segue est10 (= sk2).
- 11/12: investigação do **trecho pesado do início do combate** (§5): é o PPU, nas funções de colisão.
- 11/12: vperm por PSHUFB sem ganho pelo critério; formato E das folhas de colisão (5,7x mais rápido no teste
  sintético) abaixo do limiar fixado; 52A4 encerrado (o build já tinha o que o estudo propunha).
- 11/12 tarde/noite: decisões do Celso (§6), pacote por acúmulo pa1 em andamento (§7).

---

## 3. Como medimos hoje (protocolo v1.4)

- **Cenários (ordem do Celso de 11/12 ~18h15: só Gaia):**
  - **horda**: save congelado do combate com dezenas de mortos-vivos, 170 s por rodada;
  - **Gaia início em God**: Novo Jogo, Kratos ergue a espada, a fala, chegada dos inimigos; 200 s por rodada.
- **Janela**: do início dos ataques até +120 s, sem descarte (os 10 s iniciais são os mais pesados). Par inválido se
  alguma janela ficar abaixo de 118 s.
- **Cache de shaders quente**, restaurado de uma cópia congelada (hash conferido) a cada rodada, nos dois lados.
- **Série**: 16 pares ABBA alternando os cenários (`ab_dois.sh`). Critério: t pareado ≥ 2,5. Sempre relatados: média,
  1% low, p99 e quadros ≥ 50 ms.
- **Ruído (A/A)**: menor diferença detectável ~0,98 q/s na horda e ~0,85 no Gaia/God.
- **Referências v1.4** (não são ganhos): horda 38,06 q/s (1% low 16,0; ≥ 50 ms 20,5 por rodada); Gaia/God 38,27
  (23,7; 5,4).

---

## 4. Dúvidas e problemas — como resolvemos

### 4.1 "O jogo está a 19 q/s?" — contagem dupla (11/11)
O contador do live draw contava cada quadro duas vezes. O contador do próprio jogo e o de flips do GCM davam a
metade: eram ~10 q/s reais. Desde então só se usa quadros reais (fps_real.py, [flipus]); a tabela do README começa
nessa base.

### 4.2 Travada 0x51 (15–17/11)
O jogo parava com o label 0x51 preso. Caçadas de centenas de boots e cenas, com contadores de relatórios e consumos
do flag, mostraram a causa: um PUTLLC da SPU apagava o zero que o RSX tinha acabado de gravar no flag do RsxSync
(a ponte gravava fora do lock de linha). Correção: lock da ponte (`PS3_RSX_STORE_LOCK`), A/B sem custo; 8
apagamentos sem o lock contra 0 com ele.

### 4.3 Desync da FIFO do RSX (17–18/11)
O RSX às vezes lia dado como comando. A causa: PUTs de SPU gravam o fluxo do RSX sobre saltos-para-si no começo de
cada linha de 128 B, e a nossa cópia gravava a 1ª palavra antes do resto. Correção `spu_put_copy` (o buraco por
último): 0 em 40 na caçada seguinte. Um resumo foi para o Arnaldo.

### 4.4 Contenção 3 nas listas EDGE travava 10% dos boots (25/11)
A suspeita inicial era dependência de ordem do jogo; foi refutada (0 sobreposições em 750 mil jobs). A causa real
era uma corrida na 1ª chamada dos núcleos nativos (`static on=-1, sombra=-1`), que fazia uma thread restaurar a LS de
outra. Corrigido; +4,2 q/s; 40 boots e 21 rodadas longas sem travar.

### 4.5 MLAA: DMAs descartados (02/12)
As tarefas do antisserrilhado gravavam numa página protegida pelo RSX, e os 10,7 milhões de DMAs eram recusados em
silêncio. Com `SPU_DMA_PROT_OK=1`: de 18,6 para 22,3 q/s, com imagem, 1200 s e saves conferidos.

### 4.6 Ganhos falsos
- Tirar os limites de float (07/11) "ganhava 14%" mas deixava a fase amarela (NaN): o trabalho mudava. Os limites
  ficam.
- O rastro de 4 s sugeriu ganho em 7:4, mas os pares limpos deram −0,8: só vale o A/B.
- 4:2 dava 32 q/s com IMAGEM ERRADA (a wid 4 tem dependência entre jobs): rejeitado.
- **11/12 (hoje):** o rastro "depois" de 10/12 caiu num trecho curto de vídeo (cellVdec, quadros de ~9 ms) e criou a
  falsa diferença de +1,9 ms entre o início e o resto do combate. Com o trecho limpo, o "depois" não é mais leve.

### 4.7 Ruído do benchmark
Ganhos de 0,3–0,5 q/s não se distinguiam. Resolvido com o benchmark congelado, o A/A, a média como métrica
principal, o cache quente e a ABBA com critério fixado antes. A janela de 60 s foi testada e reprovada (fica 120 s).
Também se conferia a carga externa da máquina (`maq_outros.py`): o Celso usa o PC à tarde e um build do Zelda chegou
a contaminar pares.

### 4.8 Retomada agendada travando (26–30/11)
A tarefa agendada não herda o modo de permissão e parava no 1º comando; ficaram 4 dias sem trabalho. O Celso criou o
settings.json com as permissões em 02/12. Regra desde então: nunca encerrar o turno esperando build ou medição.
Hoje ainda houve uma espera de permissão (~17:28–17:49) que atrasou a cadeia pa1.

### 4.9 Duas sessões na mesma máquina (09/12 e 11/12)
Uma retomada agendada iniciou uma série fora da ordem entre dois builds da sessão principal. A solução foi o
`reserva.py`: token, supervisor, bloco de 8 h com passagem automática, `executar` para tudo que é pesado, fila.md só
pelo dono. Em 11/12 o Celso corrigiu mais dois pontos: sem a reserva, nunca editar o fila.md; a PAUSA é exclusiva
dele (a IA não cria).

### 4.10 Tumba de Ares (10–11/12)
A campanha guiada por imagem prendeu duas vezes na mesma grade. A tg1 (36 toques rápidos de círculo em 4 posições)
não a abriu. **Decisão do Celso (11/12):** frente suspensa; pendência "progressão bloqueada na grade da Tumba de
Ares; hipótese principal: roteiro (Círculo rápido na posição certa); não investigada no jogo". Scripts, capturas e
saves guardados.

---

## 5. O que limita o quadro hoje (o que sabemos)

- O quadro é uma **cadeia de esperas** entre o PPU e as listas SPU (EDGE, RenderJobs, ModelServerPrep). Acelerar um
  elo só costuma virar espera em outro.
- **Trecho pesado do início do combate de Gaia** (0–30 s a ~36 q/s, contra 39–42 depois): três evidências
  independentes apontam o PPU principal.
  - Sensibilidade: +3 ms no PPU custam −3,17 q/s ali (t −6,95).
  - Perfil: crescem as funções de **colisão contra a malha do cenário**, func_00247E5C (varredura de caixas) e
    func_00293A88 / 00293BF0 (teste por triângulo), de ~0,45 para ~2,1 ms por quadro.
  - Curva das 32 rodadas.
- Não é shader, nem a wid 6, nem o vperm sozinho. A wid 7 (RenderJobs) é muito sensível, mas pesa igual o tempo todo.

---

## 6. Decisões do Celso em 11/12

1. Gaia principal = **God** (o Titan pesou igual dentro da resolução; os resultados dele ficam guardados).
2. Janela de 60 s: não; fica 120 s com 16 pares.
3. Horda em **170 s** por rodada.
4. **Pacote por acúmulo** autorizado: mudanças exatas se somam num pacote, com um único A/B final; não se somam ganhos
   individuais.
5. Campanha encerrada; depois, Tumba suspensa e **só os dois cenários de Gaia** para medir. Saves novos virão dele.
6. Plano contínuo: não parar, uma tarefa pesada por vez, relatório diário até 13 h, envio às terças.

---

## 7. Onde estamos AGORA (11/12 ~18h)

**Padrão em uso:** est10 (= sk2), ~38–39 q/s nos cenários de Gaia (cache quente, v1.4).

**Em execução: pacote pa1**, com protocolo e critérios fixados antes, em `protocolo_medida.md`:
- **P1 = vperm por PSHUFB.** Sombra no jogo: 0 diferenças em 272,6 milhões de chamadas (horda) e 352,3 milhões
  (Gaia/God).
- **P2 = núcleo nativo "E" das duas folhas de colisão**, que roda o laço em registradores SSE na ordem do PC.
  - Exato em 160.000 casos sintéticos.
  - Entra por um gancho com chave: `GOW3_PK_E=0` retira, `GOW3_PK_E_SOMBRA=1` liga a sombra.
  - O teste do gancho nos 3 modos bateu com o traduzido, e o controle negativo da sombra funcionou.
  - Duas falhas de percurso:
    - o 1º build falhou porque `vm_read32` no código real é macro do modelo de memória; corrigido com `PPU_MM_SNAP`;
    - a 2ª tentativa foi interrompida para a tg1 rodar antes.
- **Situação às 18:06:** o build epa1 saiu certo, com o gancho conferido no exe e no texto com registradores locais
  (hash 9350c9fb… contra est10 61760244…). Agora roda a sombra do P2 na horda.
- **Sequência a seguir:** sombra na horda → sombra no Gaia/God → conferência de imagem → **série única pa1**
  (16 pares, ~4 h), só se a sombra der 0 diferenças com chamadas > 0.
- **Critério do pa1:**
  - Benefício: q/s com t ≥ 2,5 em um cenário.
  - Regressão relevante: t ≤ −2,5, queda maior que a MDD, caudas piores, ou falha de imagem ou de sombra.
  - Inconclusivo: o pacote fica desligado e o trabalho segue para alvos maiores.

---

## 8. Pendências e perguntas abertas

- **Envio aos repositórios:** o plano diz "terças sem esperar OK" e a sua mensagem de hoje confirma. O prompt da
  tarefa agendada ainda diz "nunca push sem OK numa sessão". Convém alinhar o prompt (registrado em Perguntas).
- **Melhorias por acúmulo** já resolvidas pela autorização do pacote. Perguntas antigas que seguem registradas no
  fila.md: save "gaia_inicio", horda 170 s (já adotado).
- **PRs #1 e #2 do Arnaldo** no repositório compartilhado (abertos desde 29/10): não mexidos, esperando você.
- **Problemas conhecidos em aberto:**
  - travada rara de inicialização (diagnóstico automático ligado);
  - duas quedas Vulkan do RSX de 24/11;
  - sombra de borda reta no chão (comparar com o RPCS3);
  - "builder" para gerar os dados locais no PC de quem instala.
- **Tumba:** suspensa até chegarem saves novos.

---

## 9. Próximos passos (frente B, depois do pa1)

1. Fechar o pa1 (resultado pelo critério fixado; se aprovado, validação de 30 boots, 1200 s, saves e imagem antes do
   padrão).
2. Colisão, o alvo maior: custo detalhado de func_00247E5C / 00293A88 / 00293BF0 (triângulos por objeto, chamadas,
   onde vai o tempo), versões mais rápidas exatas, medição nos dois cenários de Gaia.
3. EDGE e ModelServerPrep (wid 4), os maiores pesos entre as listas SPU.
4. Quando o Celso mandar saves novos: roteiro, 3 rodadas de reprodutibilidade e parecer para cada um; cenário novo só
   com A/A e decisão dele.

Arquivos de referência: `GOW3_trabalho/fila.md` (ordem e estado), `ps3kit_integrado.md` (diário técnico),
`protocolo_medida.md`, `GOWPS3/native/game/HISTORICO.md` e `LEIA-ME.md`, e `GOWPS3/README.md` (tabela de evolução).

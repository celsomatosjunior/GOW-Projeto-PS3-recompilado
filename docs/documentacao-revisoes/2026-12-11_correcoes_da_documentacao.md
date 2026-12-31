> **Documento histórico (11/12/2026).** Proposta e correções que reescreveram a documentação do GOWPS3. Os links relativos referem-se à estrutura do repositório [GOWPS3](https://github.com/celsomatosjunior/GOWPS3/tree/native-recomp), não a este espelho.

# Reorganização e correção da documentação do GOW3 nativo

Ordem do Celso, 11/12/2026. Base: a leitura do repositório publicado (GOWPS3 `native-recomp`, commit `ed77353`) e o
relatório de 11/12. Este documento descreve **o que** corrigir, **onde** e **como** reorganizar. O modelo do resultado
está em `PROPOSTA_DOCUMENTACAO_GOW3.md`. Execute como trabalho leve, sem disputar a máquina com as séries.

---

## 0. Regras gerais

1. **Preservar, não apagar.** Nenhuma informação do histórico é descartada. O que sai de um documento vai para o
   lugar certo. Tentativas descartadas, medições invalidadas e razões das decisões ficam registradas.
2. **Separar estado atual, histórico e plano.** Cada documento responde a uma pergunta só (ver §1).
3. **Fonte única para o estado atual:**
   - os números **atuais** de desempenho e o estado do build ficam em `ESTADO_ATUAL.md` (o README traz um resumo
     curto e aponta para lá);
   - o protocolo de medida **vigente** fica em `MEDICOES.md`;
   - a tabela "Ligado por padrão / como desligar" fica em `ESTADO_ATUAL.md`;
   - o que é publicado, o que é gerado localmente e o que falta gerar fica em `REPRODUTIBILIDADE.md`.
   - **Números históricos não são centralizados:** o HISTORICO e os estudos datados (auditorias, comparação com o
     ps3kit, Longshot) conservam as medidas originais, com a data e o protocolo da época.
4. **Toda afirmação de estado leva data.** Exemplo: "em 11/12/2026, ~38–39 q/s reais nos dois cenários de Gaia".
5. **Distinção obrigatória, no topo do README e do ESTADO_ATUAL:** "o desenvolvimento chegou a ~38–39 q/s reais nos
   benchmarks" **não é** o mesmo que "qualquer pessoa reproduz isso a partir do repositório". O resultado de uma
   instalação limpa (~19 q/s) é de 02/12, de outro protocolo e de uma só máquina: não é medição atual, não é garantia
   para outro PC e não se compara diretamente com os 38–39.
6. **Números de protocolos diferentes nunca aparecem juntos sem separação.** Toda tabela diz o protocolo, o cenário
   e o estado do cache.
7. **Nada de "hoje" sem data** em texto que vai ficar no repositório.
8. **Contagem dupla:** só o contador `[fps]` do live draw contava cada quadro duas vezes, até 11/11. Identifique
   quais valores do HISTORICO vieram desse contador e marque-os uma vez. Valores já corrigidos ou medidos em quadros
   reais (a tabela do README desde 17/11, os registros com `[flip]`/`[flipus]`) **não** devem ser divididos de novo.
9. **"Sem diferença detectada" não é equivalência.** Escreva "não mostrou diferença detectável nas condições
   testadas (t = …)", nunca "pesou igual", "é equivalente" ou "não há regressão". Vale para o A/A, para Titan contra
   God e para a ausência de regressão de qualquer mudança.
10. **Ganhos históricos não são parcelas somáveis.** Cada ganho foi medido sobre a base da época. Escreva "ganho
    medido em <data>, sobre a base de então"; não some valores nem projete o ganho de hoje a partir deles.
11. **Licenças:** confira no commit de origem de cada componente. Onde os documentos divergem (por exemplo, o
    ascension-native), não resolva copiando uma das versões: verifique a origem, registre o que encontrou e a data, e
    me avise se a origem não tiver arquivo de licença.
12. **Nada de limpeza destrutiva como receita padrão.** Para aplicar os patches, o guia indica um checkout novo numa
    pasta nova. `git clean -fdx` pode apagar arquivos locais importantes; se aparecer, só como último recurso, com
    o aviso.
13. Português do Brasil, frases curtas, nomes técnicos em `código`.

---

## 1. Estrutura nova

| Arquivo | Pergunta que responde | Origem do conteúdo |
|---|---|---|
| `README.md` | O que é o projeto, onde está (resumo), o que falta, créditos | README atual, encurtado |
| `native/docs/ESTADO_ATUAL.md` (novo) | Qual é a versão funcional, o que está ligado, o que é experimental, quais problemas estão abertos, próximos marcos | "Estado atual" do LEIA-ME, tabela "Ligado por padrão", "Problemas conhecidos", parte do README |
| `native/game/LEIA-ME.md` | Como instalar, compilar, rodar, atualizar e resolver problemas | LEIA-ME atual, só a parte de instalação e uso |
| `native/docs/ARQUITETURA.md` (novo) | Como o sistema funciona | trechos espalhados no README, LEIA-ME e HISTORICO |
| `native/docs/MEDICOES.md` (novo) | Como medimos e decidimos | "Como medimos" do README, `protocolo_medida.md` local (sem endereços do jogo) |
| `native/docs/VALIDACAO.md` (novo) | O que foi testado, quanto, com qual versão, e o que falta | relatórios, HISTORICO |
| `native/docs/REPRODUTIBILIDADE.md` (substitui o `PLANO_BUILDER.md`) | O que é publicado, o que é gerado localmente, o que falta | `PLANO_BUILDER.md` + "Publicado e local" do README |
| `native/game/HISTORICO.md` | O diário, por data | HISTORICO atual, reorganizado |
| `native/docs/ORIGEM_COMPONENTES.md` | Origem e licença de cada componente | atual, corrigido |
| `native/docs/IDEIAS_LONGSHOT.md` | Estudo datado + o que foi experimentado | atual, com seção de resultados |
| `native/README.md` | Índice da pasta `native` | atual, com os documentos novos |

Mantenha sem mudanças de conteúdo: `AUDITORIA_PS3RECOMP.md`, `PESQUISA_ECOSSISTEMA.md`, `PS3KIT_COMPARACAO.md` (só
acrescente no topo, se não houver, "documento datado de <data>; o estado atual está em ESTADO_ATUAL.md").

Mova o `PLANO_BUILDER.md` com `git mv` para `REPRODUTIBILIDADE.md`, para o histórico do arquivo continuar.

---

## 2. Correções específicas, verificadas no `ed77353`

### 2.1 `native/docs/ORIGEM_COMPONENTES.md`

- **Linha 18:** "O ps3recomp e o GOWPS3 são MIT." **Errado.** O ps3recomp é MIT; o GOWPS3 é **GPL-2.0-only**
  (arquivo `LICENSE` da raiz).
- **Linha 21:** "Sem a ponte (com `PS3_RSX=live`, o live draw), o resto continua MIT." **Errado como está.** Escolher
  o renderizador ao rodar não muda a licença de um executável que liga a ponte. Separe:
  - a licença de cada **código-fonte**;
  - a licença do **executável distribuído**: o que está ligado define a obrigação. Um executável que liga a ponte
    (`gpu/`) é GPL-2.0, qualquer que seja o renderizador escolhido ao rodar. Mesmo um executável sem a ponte continua
    contendo o código do GOWPS3, GPL-2.0-only.
- **Licença de cada componente:** confira no commit de origem, como a regra do próprio arquivo pede, e registre a
  data. Atenção ao **ascension-native**: a tabela "Só local" diz "sem arquivo de licença (uso autorizado em 12/11)".
  Confira no commit `8157f09`; registre o que achou; se não houver arquivo de licença, mantenha "sem arquivo de
  licença; uso e publicação autorizados pelo Arnaldo em <data>" e me avise. Faça o mesmo com o gow-ascension-pc e
  com o ps3kit fora de `gpu/`.

### 2.2 `README.md`

- **Linha 138:** "Os ~35 FPS de hoje" — desatualizado. Remova ou reescreva com data.
- **Linha 232:** "~35,5 FPS reais" — confira o contexto; se for estado atual, corrija; se for histórico, deixe datado.
- **Protocolos:** as descrições completas da v1.3 e da v1.4 saem do README e vão para `MEDICOES.md`.
- **Tabela de evolução:** sai do README. Vai para `MEDICOES.md` (histórico dos protocolos) ou para o HISTORICO,
  separada por protocolo. No README fica só a referência atual, por cenário, com link.
- **"Avanços recentes":** diário técnico. Resuma em poucas linhas e leve os detalhes para o HISTORICO.
- **"Publicado e local":** é o texto mais preciso sobre reprodutibilidade. Leve-o para `REPRODUTIBILIDADE.md` e
  deixe no README um resumo com o link.
- **"Espelho em main":** o `main` do GOWPS3 tem só o README espelhado; o código nativo está no `native-recomp`.
- **Campanha:** não escreva "validada até a Tumba de Ares". O que foi verificado: Gaia (início e horda), e um save do
  RPCS3 que abre a Tumba de Ares e chega à grade depois do altar. **Não houve progressão contínua testada** do início
  do jogo até a Tumba.
- O README deve ficar com no máximo ~250 linhas.

### 2.3 `native/game/LEIA-ME.md`

- O bloco **"Estado atual (11/12/2026)"** é uma lista de ganhos de 02 a 11/12. A lista vai para o HISTORICO; a tabela
  "Ligado por padrão" vai para `ESTADO_ATUAL.md`; no LEIA-ME fica um link.
- Ele mistura protocolos ("~35,5 na luta de referência" e "~38–39"). Resolva na mudança acima.
- A seção **"Medida"** vai para `MEDICOES.md` ("Referência inicial ~37,5 (08/12)" está desatualizada; preserve-a
  como histórico, datada). No LEIA-ME fica só como **rodar** uma medida.
- **"Problemas conhecidos"** vai para `ESTADO_ATUAL.md`, com estes ajustes:
  - "Progressão além da Tumba de Ares — Na fila": desatualizado. Registre a sequência (ver §4.2).
  - Linha da "instalação só a partir do repositório": reescreva por etapas e com a data de cada medida (§0.5).
- **Testes longos:** o texto atual diz "1.200 s rodam sem travar (parte em combate; depois o Kratos morre e o teste
  segue na tela de morte)". Preserve essa precisão: informe separadamente o tempo de execução, o tempo em combate e
  o tempo na tela de morte, se souber. Nunca escreva "1.200 s de combate".
- **Duas receitas, completas, sem espaços reservados:**
  1. **Receita mínima reproduzível:** o que qualquer pessoa consegue fazer a partir do repositório e da própria cópia
     do jogo, passo a passo, com o resultado observado em <data> e o aviso de que não é garantia para outro PC.
  2. **Configuração completa de desenvolvimento:** os passos opcionais e o que ainda não tem gerador.
- **Patches:** substitua o `git clean -fdx` como receita padrão por um checkout novo numa pasta nova (§0.12).
- Explique quais padrões **só são aplicados pelo comando `rodar`** do `gow3_build.py` (`SPURS_MAXCONT_WID`,
  `SPURS_NSPUS` e outros) e o que acontece se alguém rodar o executável diretamente. Confira a lista no código.
- Na tabela de passos opcionais, os ganhos aparecem como "medido em <data>, sobre a base de então" (§0.10).

### 2.4 `native/game/HISTORICO.md`

Estado verificado: começa com o guia de instalação antigo (linhas 1-72), depois "Onde está (28/10)" (73), "Compilar
sobre o ps3kit" (218), "Ponto de retomada" (269) com entradas em ordem inconsistente (por exemplo, "11/12 tarde"
antes de "11/12 manhã" e de "11/12 madrugada"; "18/11" depois de "17/11 noite"), um trecho em ordem cronológica de
30/10 a 11/11 (a partir da linha ~1.800) e, no fim, seções de instalação de novo (LLE da libsre, Save, "O que
esperar").

Reorganize assim:
1. **No topo:** título, uma frase dizendo que é o diário e que o estado atual está em `ESTADO_ATUAL.md`, uma nota
   sobre a contagem dupla (§0.8, dizendo quais valores foram afetados) e um **índice por mês**.
2. **Corpo por mês**, cada mês em **ordem cronológica**, cada entrada com data e período.
3. **As instruções de instalação antigas** vão para uma seção final "Instruções antigas (outubro de 2026), mantidas
   como registro", com o aviso de que não valem mais.
4. O texto de cada entrada não muda, exceto erro factual comprovado (marque "[corrigido em <data>: ...]").
5. Se ficar grande demais, divida por mês (`HISTORICO_2026-10.md` etc.) com o `HISTORICO.md` como índice.
6. **Prova de que nada se perdeu, por conteúdo:**
   - antes de reorganizar, guarde uma cópia do arquivo original;
   - com um script, normalize os dois textos (espaços, quebras de linha) e divida em parágrafos;
   - confira que **todo parágrafo** do original aparece no novo (exceto os cabeçalhos trocados), e liste os que não
     aparecem;
   - o commit registra: o número de parágrafos do original, quantos foram encontrados no novo e a lista dos que
     mudaram de propósito, com o motivo.

### 2.5 `native/docs/PLANO_BUILDER.md` → `REPRODUTIBILIDADE.md`

- O cabeçalho diz "só documentação, 09/12/2026", mas a tabela já marca passos implementados. Reorganize em
  **implementado** (data, comando, resultado medido e a data dele), **parcial** e **planejado**.
- Inclua o build incremental (09/12) e a rotação do log de compilação.
- Traga a seção "Publicado e local" do README.
- No topo, o que uma instalação limpa alcançou, com data, cenário e protocolo (§0.5).

### 2.6 `native/docs/IDEIAS_LONGSHOT.md`

- Mantenha o estudo original como **referência datada (09/12/2026)**.
- Acrescente no fim "Resultado do que foi experimentado", item por item (modelo na proposta). As estimativas antigas
  de custo não aparecem como trabalho pendente.

### 2.7 `native/README.md`

- Acrescente os documentos novos à tabela e à ordem de leitura.

---

## 3. Conteúdo dos documentos novos

Modelos completos em `PROPOSTA_DOCUMENTACAO_GOW3.md`. Pontos que não podem faltar:

### 3.1 `ESTADO_ATUAL.md`
1. Data da atualização.
2. Versão funcional: ramo, executável (nome e hash), commits do GOWPS3 e do ps3recomp.
3. Resultados atuais por cenário (protocolo, cache, média, 1% low, p99, quadros ≥ 50 ms).
4. A distinção da §0.5.
5. Ligado por padrão, com o que só o `rodar` aplica.
6. Experimentos em andamento, com a etapa exata (§4.4).
7. Problemas conhecidos.
8. Frentes suspensas, com a sequência de decisões (§4.2).
9. Próximos marcos: **30 q/s passado em 04/12; 45 e 60 q/s pendentes**; campanha; instalação para terceiros.

### 3.2 `ARQUITETURA.md`
Inclua o caminho de um quadro **como dependências e sobreposições observadas nos rastros**, não como uma sequência
fixa (§4.5).

### 3.3 `MEDICOES.md`
Cenários, roteiros, saves congelados, cache, janela, métricas, A/A, A/B em ABBA, os critérios de decisão (§4.6), as
regras de invalidação, o histórico dos protocolos e as medidas invalidadas com o motivo.

### 3.4 `VALIDACAO.md`
Para cada área: o que foi testado, quantas vezes, por quanto tempo, com qual versão e o que falta. Testes longos com
o tempo de combate separado. Campanha descrita pelas áreas e transições efetivamente verificadas.

---

## 4. Pontos do relatório de 11/12 a resolver nos documentos

1. **Trecho pesado de Gaia e a colisão.**
   - Diga qual medida foi invalidada (a diferença de +1,9 ms entre o início e o resto do combate, do rastro de
     10/12, que caiu num trecho de vídeo) e por quê.
   - Diga se o perfil das três funções (~0,45 → ~2,1 ms por quadro) usou a mesma janela contaminada. Se usou, marque
     como a refazer; se não, diga de onde veio.
   - A sensibilidade de +3 ms no PPU prova que o PPU limita o trecho; **não** prova que as três funções explicam toda
     a diferença.
2. **Tumba de Ares — registre a sequência de decisões, com horário e referência:**
   - tarde de 11/12: o Celso autorizou investigar a grade com os saves existentes (frente A, rodada tg1 preparada);
   - 11/12, ~17h20–17h33: a tg1 foi encaixada antes do pa1, com a PAUSA das 17h22 e a retirada às 17h33
     [confirmar se a tg1 chegou a rodar e o resultado];
   - 11/12, 17h58: ordem do Celso "parar de rodar na tumba, focar só nos dois cenários de Gaia; depois mando outros
     saves" (mensagem do Celso nesta data; registre a referência da sessão).
   - Estado vigente: **suspensa** até os saves novos. Se houver ordem posterior, ela prevalece e entra na sequência.
3. **Ramos.** O `main` do GOWPS3 é a etapa do launcher, com o README espelhado; o código nativo está no
   `native-recomp` (e no `main` do repositório compartilhado).
4. **Pacote pa1.** Mostre a etapa, com horário e evidência: exatidão sintética → build com o gancho conferido (hash)
   → sombra na horda → sombra no Gaia/God → imagem → série A/B → decisão → integração. Só a última o coloca no padrão.
5. **Caminho do quadro.** Os documentos atuais sugerem uma ordem fixa (BatchJobList → RenderJobs → EDGE →
   ModelServerPrep), que não foi demonstrada. Descreva o que os rastros mostram, com a data de cada um: quais listas
   o PPU espera, quais rodam ao mesmo tempo, quais dependem de quais (por exemplo: a `ModelServerPrep` serial; o lote
   da instância "Little" antes da publicação da `ModelServerPrep`, rastro de 06/12; as RenderJobs nos primeiros
   ~10 ms e a EDGE até o fim do quadro, rastro de 03/12).
6. **Critérios de decisão (MEDICOES e ESTADO_ATUAL):**
   - **Mudança individual** (como no item 5 de 10–11/12): critério fixado antes da série; ganho num cenário só é
     resultado específico, registrado, sem ativar globalmente nem descartar sem analisar o outro.
   - **Pacote por acúmulo (autorização do Celso de 11/12):** mudanças **exatas** (testes sintéticos, capturas reais e
     sombra quando couber), cada uma retirável sozinha, formam um pacote experimental num ramo à parte. O conjunto é
     medido num único A/B contra o padrão, nos dois cenários de Gaia, com critério fixado antes. Para entrar no
     padrão, o conjunto precisa **demonstrar benefício** (no pa1: t ≥ 2,5 em pelo menos um cenário) e **não mostrar
     regressão relevante** (t ≤ −2,5, queda maior que a menor diferença detectável, caudas piores, falha de imagem,
     de sombra, de estabilidade ou de saves) em nenhum dos dois. Não se exige ganho significativo nos dois cenários.
     Não se somam ganhos individuais. Inconclusivo: o pacote fica desligado.

---

## 5. Como fazer

1. **Quando:** trabalho leve, durante as séries.
2. **Reserva:** os documentos do repositório são compartilhados; edite com a reserva.
3. **Commits** (cada um pequeno e revisável):
   1. licenças no `ORIGEM_COMPONENTES.md`, conferidas na origem;
   2. `ESTADO_ATUAL.md` e `MEDICOES.md`;
   3. LEIA-ME com as duas receitas completas;
   4. `REPRODUTIBILIDADE.md` (`git mv` do `PLANO_BUILDER.md`);
   5. `ARQUITETURA.md` e `VALIDACAO.md`;
   6. HISTORICO reorganizado (commit próprio, com a prova por conteúdo da §2.4);
   7. `IDEIAS_LONGSHOT.md` com os resultados;
   8. README e `native/README.md`, por último.
4. **README espelhado no `main`:** com os links `native/...` trocados por links absolutos para o `native-recomp`.
5. **Conferências antes de cada commit:**
   - `check_no_game_data.py`;
   - nenhum link interno quebrado (todos os `](...)` relativos);
   - nenhum número de **estado atual** fora do `ESTADO_ATUAL.md` e do resumo do README (números históricos ficam
     onde estão, datados);
   - toda afirmação de estado com data;
   - nenhum "equivalente", "igual" ou "sem regressão" sem a ressalva da §0.9;
   - nenhum espaço reservado ("copiar de...", "[confirmar]") no que for publicado.
6. **Envio:** no envio normal de terça (15/12), aos dois repositórios.

---

## 6. Critério de pronto

- Um leitor novo entende, só pelo README, o que é o projeto, onde está, o que **não** está pronto e onde ler mais.
- Quem quer instalar encontra no LEIA-ME uma receita completa, sem espaços reservados, e sabe o que esperar dela.
- O estado atual aparece num lugar só, com data, cenário, protocolo e estado do cache; o histórico conserva as medidas
  originais, datadas.
- O HISTORICO tem índice e ordem cronológica, e a prova por conteúdo mostra que nenhum parágrafo se perdeu.
- As licenças foram conferidas na origem e estão iguais em todos os documentos.
- O relatório final desta tarefa lista o que mudou em cada arquivo e o que ficou para depois.

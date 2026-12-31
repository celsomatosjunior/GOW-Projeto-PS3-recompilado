# GOW3 nativo: relatório de 02/11 a 17/11/2026

## Resumo

| | 02-04/11 | 17/11 |
|---|---|---|
| Quadros reais/s na fase do Poseidon | ~10 (o contador antigo mostrava "17-19") | **~12,5-13** |
| Tempo por job EDGE (`edge_ms.py`, us/job) | ~42 | **~29,5** (-30%) |
| Renderizador | live draw próprio | **ponte do RSX do RPCS3** (do ps3kit do Arnaldo), padrão |
| Listas EDGE | gerenciador Wws traduzido | **executor Wws próprio em C**, padrão |
| Travadas | raras, sem causa achada | causa da antiga **achada e corrigida**; 1 caso novo em ~400 execuções |
| RPCS3 na mesma cena | ~22 | ~22 (o nativo está em ~57-60% dele) |

Tudo está commitado localmente. O `native-recomp` (24a89d2) vai para os dois repositórios na terça, 24/11.

## Linha do tempo

- **04-06/11, versões v13 a v20 (~+20% somadas):**
  - Núcleos nativos do EDGE (skinning, normalização, iluminação, normais): -6,4% por job.
  - Limites por fluxo no tradutor: -2%.
  - Prioridade do PPU.
  - `-pre-RA-sched=list-burr`: ~-2%.
  - Gravação só dos registradores vivos (`--spu-vivos`): -2,5%.
- **06-08/11, estabilidade:**
  - `dcbz` coerente: 0 travadas em 100 inicializações.
  - v21: 0 em 160, e 15 min estáveis.
  - Detectei um falso ganho de 14%: tirar os limites de float mudava o trabalho do jogo e deixava a fase amarela. Os limites ficaram.
- **09/11, experimentos neutros, desfeitos:**
  - Cache dos stubs lqd/stqd.
  - Núcleo nativo 0xFA78.
  - Medição de ruído (A/A): ±0,7 us/job por execução.
- **11/11, três viradas:**
  1. **Gravador e reprodutor de jobs SPU.** Permite medir mudanças do tradutor sem rodar o jogo e conferir a exatidão byte a byte.
  2. **Correção da métrica.** O `[fps]` contava cada quadro duas vezes, então os "19" eram ~10 reais. O RPCS3 está ~2,2x à frente, não 85%.
  3. **Ponte do RSX do RPCS3** integrada, com o código do Arnaldo e a licença GPL-2.0.
- **12/11:**
  - Decodificador de índices do ascension-native do Arnaldo: exato, ~-1%.
  - **Executor Wws próprio:** us/job 38,4 -> 32,4 (-16%), quadros reais 9,5 -> 10,8.
- **13-14/11, tradutor SPU:**
  - Pacote `shufb-inv` + `SPU_CFLT_INT`: -1,3%.
  - LS espelhada: exata, mas +3% no jogo. Ficou desligada.
  - Atalho do despacho indireto: neutro.
  - O perfil ficou plano: nenhuma função passa de ~3,5%.
- **15/11:**
  - **Recarga após chamadas** (`--spu-recarga`): -2,2%.
  - **Fusão da folha 912f:4C48:** lista 4 -6,4%, SPU total -2,5%, job -11,7%.
- **16/11, travada do label 0x51 explicada:**
  - Um `PUTLLC` da SPU apagava o zero que o RSX gravava no flag do RsxSync, porque a ponte gravava fora do lock de linha.
  - Prova com o guarda: 8 apagamentos sem o lock, 0 com ele.
  - **Corrigido** com `PS3_RSX_STORE_LOCK`, sem custo de velocidade (-0,3%, EP 0,5).
- **17/11:**
  - Push da terça.
  - 200 inicializações sem travada.
  - **`integra-17nov` validado** (exato; A/B 12+12 sem regressão; 0 travadas; combate 2x600 s) e cópia limpa ok.
  - Mesclado no `native-recomp`.

## Meus erros (para você saber onde conferir)

- **A contagem dobrada de quadros** durou de 02 a 11/11 sem eu perceber. Os A/B entre versões continuaram válidos (o mesmo fator nos dois lados), mas a comparação com o RPCS3 estava errada.
- **O diagnóstico de saltos do FIFO (16-17/11) nunca compilou.** As strings tinham quebras de linha, e a biblioteca do RSX não foi recompilada depois disso. Assim, a caçada de 100 cenas rodou sem ele, e só percebi na cópia limpa. Já está corrigido e registrado: mudanças em `gpu/` exigem `build_gpu.cmd`.
- **Ganhos da reprodução que não apareceram no jogo:** LS espelhada, empacotador de 54 bytes, núcleo 0xFA78. A regra "exatidão, depois A/B no jogo" segurou todos, mas custou dias.

## Dúvidas e decisões que dependem de você

1. **Próximo salto de desempenho.** O perfil está plano, e ajustes no tradutor já rendem 1-2% cada. O Arnaldo chegou a ~60-65% do RPCS3 tornando módulos inteiros nativos (o 218 de geometria) e levando vértices para a GPU. Vale investir semanas em módulos EDGE inteiros nativos, ou portar mais coisa dele? Ou continuamos em ganhos pequenos e seguros?
2. **Outras listas Wws (wids 0-7).** O teto estimado é ~30% do ganho que o executor deu nas EDGE. Ficou adiado. Quer que eu comece pelo wid 6?
3. **Travada do "primeiro zero perdido"** (1 em ~400 execuções com o lock). Não achei a causa, e 200 inicializações seguidas não a reproduziram. Aceitamos essa taxa enquanto caço com calma, ou prefere que eu dedique um bloco grande a isso?
4. **Desync do FIFO** (~2 em 220 cenas; numa delas virou travada). O get do RSX salta para fora do anel. Uma caçada de 40 cenas com o diagnóstico que agora funciona está rodando até ~19h.
5. **"Patamares" de us/job ~2x** vistos em 15/11, agrupados no tempo e nos dois executáveis. Não se repetiram e a causa é desconhecida. Pode ser algo da máquina (energia, temperatura, outro programa)? Você usou o PC nessa tarde?
6. **Medida do RPCS3.** Os ~22 q/s são de 05 e 11/11, na mesma luta. Seria bom você medir de novo com o PC livre, para a comparação com os ~12,5-13 de hoje ser justa.
7. **Push de 24/11.** Ele inclui o lock da ponte, a fusão da folha e o diagnóstico do FIFO (desligado por padrão). Algo que você prefira segurar?
8. **LEIA-ME com ~1.600 linhas.** Posso condensar o histórico num arquivo à parte e deixar no LEIA-ME só o estado e os comandos. Quer?

## Agora

- Rodando: `caca_fifo.sh 40 nr17` até ~19h.
- Retomada agendada para 19:30 (tarefa `gow3-retomada-16nov-tarde`).
- Uso semanal: 9%.

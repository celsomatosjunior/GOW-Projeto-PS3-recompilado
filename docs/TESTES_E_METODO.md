# Testes e método

Cada mudança passa por etapas antes de entrar na versão padrão. O objetivo é não se enganar: ganhos pequenos somem no
ruído, e travadas raras só aparecem com muitas execuções.

## Etapas de uma mudança

1. **Hipótese e critério registrados antes de medir.**
2. **Exatidão:** argumento escrito de que o resultado não muda; testes concorrentes quando há sincronização; comparação
   com a versão traduzida ("modo sombra") ou reprodução de trabalhos gravados quando possível.
3. **Inicializações:** 30 com sinais de menu e carregamento conferidos no log; mudanças em sincronização exigem 50 antes
   de entrar.
4. **Triagem:** poucas rodadas em cada cenário, para decidir se vale uma série longa.
5. **Comparação oficial (A/B):** 60 pares por cenário, número fixado antes, sem prolongar depois de ver o resultado.
   Desde 29/12/2026, no benchmark v1.5: janela de 60 s na horda e 30 s no início de Gaia, a partir de um sinal objetivo
   de início do combate.
6. **Estabilidade:** combates e saves; cada mudança entra com uma chave para desligar.

## Critério de decisão (vigente desde 26/12/2026)

- **Métrica principal:** quadros por segundo.
- **Benefício:** intervalo de confiança de 97,5% inteiramente positivo em pelo menos um cenário.
- **Sem piora relevante:** o limite inferior do intervalo de 95% acima de −1% nos dois cenários.
- **Fluidez (1% low, p99, engasgos):** bloqueia só se a piora for demonstrada além de margens fixadas antes (−2% no 1%
  low, +2% no p99, +10% na taxa de engasgos).
- Resultado inconclusivo não é "igual": fica registrado como inconclusivo.

## Estabilidade

- Falhas são agrupadas por assinatura, mas assinatura igual não prova causa igual.
- Comparações de estabilidade usam a mesma configuração, contagens com intervalo de confiança e tempo de exposição.
- "Nenhuma falha em N execuções" deixa a taxa abaixo de ~3/N, não prova ausência de falha.
- Para falhas muito raras, o mecanismo é demonstrado (reprodução controlada e série com o problema ampliado de propósito),
  em vez de contar inicializações.
- Um detector confere se os quadros continuam avançando; processo aberto e log crescendo não bastam.

## O que já foi validado ✅

- Tradução das 11.482 funções do PPU e dos módulos de trabalho das SPUs usados nas cenas testadas.
- Executor nativo da wid 4: 1.965 execuções comparadas com a versão traduzida, com efeitos idênticos; 50/50
  inicializações; combates e saves.
- Correção da travada da abertura (label 0x51, subfamília 1→2): mecanismo reproduzido e corrigido (5/5 travadas sem a
  correção, 0/5 com ela, com o problema ampliado), 180/180 inicializações e 64 combates limpos.
- Saves: criar, carregar e o autosave por checkpoint, conferidos em 18/11/2026.
- Benchmark v1.5 (29/12/2026): validado por uma comparação A/A e por um teste de sensibilidade antes de ser adotado.
- EDGE em 4 SPUs (30/12/2026): A/B de 60 pares por cenário, benefício nos dois cenários, 0 falhas em 242 rodadas.
- Encerramento limpo (30/12/2026): fechar a janela termina sem erro em 10/10 no menu, no carregamento, em combate e perto
  do save; 30/30 inicializações.
- Launcher 0.3-teste (02/01/2027), num PC e em pasta com acento: montagem do zero, jogo e saves 6/6, 30/30
  inicializações, PC sem Visual Studio recusado, cancelamento e retomada.

## Limites do que foi testado ❔

- Uma única máquina de medição; outros PCs e Windows limpo não foram testados formalmente.
- Desempenho do jogo montado pelo launcher pelo protocolo oficial (só há uma comparação preliminar).
- Dois cenários e uma dificuldade nas medições.
- Campanha depois da Tumba de Ares.
- Áudio, sem teste próprio.
- Comparação com o RPCS3 na mesma cena e protocolo atuais.

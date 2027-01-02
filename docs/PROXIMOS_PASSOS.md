# Próximos passos

Situação em 02/01/2027. ✅ concluído · 🧪 em andamento · 📋 planejado.

## Para o primeiro beta público

O primeiro beta será lançado mais tarde, na seção *Releases* deste repositório, depois destes passos:

1. ✅ Análise de viabilidade do instalador (01/01/2027): **viável com condições** — o launcher não decifra nada, o primeiro
   beta fica na edição BCES00510 01.00, e as licenças e os dados de desempenho precisam ser resolvidos.
2. 🧪 **GOW3 Launcher** com montagem local, progresso, cancelamento, retomada e mensagens simples: em teste. Versões de teste
   0.1 a 0.4, nenhuma publicada. No 0.3-teste: montagem do zero em ~33 min num Ryzen 9 5950X, jogo e saves, 30
   inicializações, cancelamento e retomada conferidos num PC. O 0.4-teste muda só créditos e licenças.
3. 🧪 **Desempenho do jogo montado pelo launcher:** hoje ~6% a 7% abaixo da versão de desenvolvimento (preliminar). Triagem das
   diferenças em andamento; o que depender de dados do jogo precisa ser gerado no PC do jogador.
4. 📋 Reforçar as verificações do preparo obrigatório e só liberar "Jogar" com ele completo.
5. 📋 **Vídeos:** resolver a reprodução com componentes que possam ser distribuídos, ou com o launcher guiando o download de
   fonte oficial, sempre com os avisos de licença.
6. Controles, saves e encerramento: 🧪 controles PS4, PS5 e Xbox; ✅ saves e logs numa pasta própria, que atualizar o
   launcher não apaga; ✅ fechamento seguro.
7. 📋 Testes em Windows limpo e em outros PCs, inclusive o combate com o jogo em pasta com acento.
8. 🧪 Obrigações de licença: textos de licença e créditos por autor já incluídos nos pacotes de teste, com os fontes
   correspondentes. A autorização de Arnaldo Lima para o `ascension-native` já foi concedida; a formalização pública dos
   termos, por um arquivo `LICENSE` no repositório de origem, cabe a ele, assim como um aviso próprio no `ps3kit`.
9. 📋 Validação final a partir do pacote extraído numa pasta limpa, e comparação de desempenho pelo protocolo oficial.
10. 📋 Publicação como pré-lançamento, com a lista de problemas conhecidos e o que não foi testado.

Outras edições do jogo ficam para depois do primeiro beta, e só serão anunciadas depois de validada a montagem completa.

## Desempenho (rumo a 45 e 60 q/s)

- ✅ EDGE em 4 SPUs medida e integrada (30/12/2026).
- ✅ Janela de medição curta (benchmark v1.5) validada e em uso.
- 📋 Encurtar as cadeias de trabalho que fecham o quadro (EDGE e wid 4), começando pelo código traduzido da EDGE.
- 📋 Comparar com o RPCS3 na mesma cena e protocolo.

## Estabilidade

- ⚠️ Investigar a GPU sem resposta.
- ⚠️ Investigar a travada da abertura (subfamília 0→1).
- ✅ Correção do encerramento (30/12/2026).
- 📋 Limite de quadros no menu e no carregamento.

## Depois do beta

- Testar a campanha completa.
- Avaliar o suporte às outras edições do jogo.
- Separar melhor o que é específico do God of War III do que pode servir a outros jogos.

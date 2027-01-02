# Próximos passos

## Para o primeiro beta público

1. 🧪 Concluir a análise de viabilidade do instalador (componentes, licenças, dependências, versões do jogo).
2. 📋 Implementar o GOW3 Launcher com montagem local, progresso, retomada e mensagens simples.
3. 📋 Automatizar tudo o que hoje é gerado à mão no PC de desenvolvimento, até a instalação feita pelo launcher chegar
   perto do desempenho de referência.
4. 📋 Validar a montagem completa a partir de cada versão suportada do jogo.
5. 📋 Controles PS4, PS5 e Xbox; saves e logs isolados; fechamento seguro.
6. 📋 Testes em Windows limpo e em outros PCs.
7. 📋 Obrigações de licença de todos os componentes, incluindo as fontes correspondentes. A autorização de Arnaldo Lima
   para o `ascension-native` já foi concedida; a formalização pública dos termos, por um arquivo `LICENSE` no repositório
   de origem, cabe a ele.
8. 📋 Publicação como pré-lançamento, com a lista de problemas conhecidos.

## Desempenho (rumo a 45 e 60 q/s)

- 🧪 Medir a EDGE em 4 SPUs.
- 🧪 Concluir a validação da janela de medição curta (benchmark v1.5).
- 📋 Encurtar as cadeias de trabalho que fecham o quadro (EDGE e wid 4).
- 📋 Comparar com o RPCS3 na mesma cena e protocolo.

## Estabilidade

- ⚠️ Investigar a GPU sem resposta.
- ⚠️ Investigar a travada da abertura (subfamília 0→1).
- 🧪 Concluir a correção do encerramento.
- 📋 Limite de quadros no menu e no carregamento.

## Depois do beta

- Testar a campanha completa.
- Separar melhor o que é específico do God of War III do que pode servir a outros jogos.

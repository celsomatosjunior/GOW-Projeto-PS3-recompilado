# MISSÃO — INVESTIGAÇÃO TECNOLÓGICA EM NÍVEL MOLECULAR

Quero que você realize uma investigação técnica extremamente profunda, sistemática, exaustiva e multidisciplinar sobre os projetos de recompilação nativa de jogos disponíveis atualmente.

Não quero uma pesquisa superficial baseada em documentação, README ou descrições públicas. Quero uma verdadeira auditoria de engenharia de software, chegando ao nível das funções, algoritmos, estruturas de dados e implementações individuais.

## 1. Fontes iniciais de investigação

Acesse:

- RecompLauncher: https://recomplauncher.com/
- Longshot — Zelda: Ocarina of Time: https://recomplauncher.com/game/longshot
- Hookshot: https://github.com/NotRexed/Hookshot

Explore todo o catálogo do RecompLauncher, identificando os respectivos repositórios, projetos derivados, ferramentas auxiliares, dependências e tecnologias utilizadas.

Dê prioridade absoluta aos projetos de recompilação de Zelda, sem negligenciar os demais projetos que apresentem soluções potencialmente relevantes para nossos trabalhos.

Investigue também o arquivo **Vodka - 0.9.2.zip**, que disponibilizarei para análise integral.

## 2. Investigação completa dos repositórios

Para cada projeto identificado, investigue:

- Código-fonte.
- Histórico completo de commits relevantes.
- Branches, tags e releases.
- Pull requests abertas, fechadas e rejeitadas.
- Issues e discussões técnicas.
- Forks relevantes.
- Submódulos e dependências externas.
- Scripts de compilação.
- Ferramentas de desenvolvimento.
- Testes automatizados.
- Benchmarks.
- Documentação interna.
- Comentários e anotações presentes no código.
- Implementações experimentais.
- Soluções abandonadas e suas possíveis justificativas.
- Limitações conhecidas.
- Problemas ainda não solucionados.
- Licenças e restrições de reutilização.

Reconstrua cronologicamente a evolução tecnológica de cada projeto, identificando os principais avanços, dificuldades encontradas e soluções desenvolvidas até o momento da pesquisa.

Não se limite à versão atual. Uma implementação antiga, experimental ou posteriormente removida pode conter uma solução valiosa para nosso projeto.

## 3. Análise em nível molecular

Desmembre cada projeto em seus componentes fundamentais.

Investigue minuciosamente, quando aplicável:

### Recompilação e processamento

- Recompilação estática e dinâmica.
- Tradução de instruções.
- Representações intermediárias.
- Geração e otimização de código.
- Inlining.
- Propagação de constantes.
- Eliminação de código morto.
- Alocação de registradores.
- Otimização de branches.
- Predição de desvios.
- Otimização de chamadas entre funções.
- SIMD, SSE, AVX2 e AVX-512.
- Tratamento de operações vetoriais.
- Otimizações de ponto flutuante.
- ABI e convenções de chamada.
- Processamento paralelo e multithreading.
- Estratégias de redução de overhead do runtime.

### Gerenciamento de memória

- Mapeamento de memória virtual.
- Tradução de endereços.
- Alocação e desalocação.
- Alinhamento.
- Coerência de memória.
- Localidade de cache.
- Prefetch.
- Redução de cópias.
- Operações atômicas.
- Barreiras de memória.
- Estratégias de acesso concorrente.
- Identificação de gargalos de latência e largura de banda.

### Renderização e processamento gráfico

- Tradução de comandos gráficos.
- Vulkan, DirectX e OpenGL.
- Compilação e cache de shaders.
- Conversão de formatos de vértices.
- Processamento de índices.
- Gerenciamento de texturas.
- Sincronização CPU–GPU.
- Redução de draw calls.
- Pipeline gráfico assíncrono.
- Gerenciamento de command buffers.
- Transferências de memória.
- Otimizações de renderização.
- Frame pacing.
- Redução de stuttering.

### Runtime e comunicação entre subsistemas

- Schedulers.
- Sistemas de jobs.
- Thread pools.
- Callbacks.
- Filas de execução.
- Sincronização entre threads.
- Mecanismos lock-free.
- Tratamento de exceções.
- Comunicação entre processadores.
- Emulação ou substituição de serviços do sistema original.
- Redução de latência entre subsistemas.
- Instrumentação e monitoramento de desempenho.

Não presuma que uma tecnologia existe em determinado projeto. Verifique sua implementação real no código-fonte.

## 4. Auditoria específica do VODKA

Extraia integralmente o arquivo VODKA disponibilizado e faça uma análise recursiva de sua estrutura.

Leia todos os arquivos relevantes, incluindo código-fonte, configurações, scripts, bibliotecas, shaders, implementações auxiliares e mecanismos de integração.

Identifique:

- A arquitetura completa do projeto.
- O funcionamento interno de cada módulo.
- Os algoritmos empregados.
- As técnicas de otimização.
- As estratégias de gerenciamento de memória e VRAM.
- Os mecanismos de gerenciamento de recursos gráficos.
- As soluções destinadas a GPUs com limitações de memória.
- Os métodos de interceptação, modificação ou integração com pipelines gráficos.
- As técnicas que possam ser adaptadas independentemente do propósito original do VODKA.

Investigue inclusive pequenas funções e otimizações isoladas que, aparentemente insignificantes, possam produzir ganhos quando combinadas com nossa arquitetura.

## 5. Cruzamento com nossos projetos

Utilize como principal referência nosso projeto de recompilação nativa de God of War III para Windows:

https://github.com/celsomatosjunior/GOWPS3/tree/native-recomp

Compare cada descoberta com nossa arquitetura atual, especialmente:

- Recompilação PPU.
- Recompilação e execução SPU.
- Executor nativo Wws.
- Sistemas de jobs EDGE e Wws_Job.
- Pipeline RSX.
- Backend Vulkan.
- Gerenciamento de memória virtual.
- Tradução e execução de instruções.
- Processamento de índices.
- Coerência de memória.
- Sistemas de callbacks.
- Sincronização entre subsistemas.
- Gargalos de processamento.
- Desempenho em processadores com diferentes arquiteturas.

Não descarte uma solução simplesmente porque foi desenvolvida para Nintendo 64, Switch, Xbox 360, PS4 ou outra plataforma.

O objetivo é extrair o **princípio tecnológico fundamental** e avaliar se ele pode ser adaptado à nossa arquitetura, respeitando as diferenças entre plataformas.

Caso existam outros projetos nossos disponíveis no ambiente de trabalho, estenda a análise a eles.

## 6. Rastreabilidade obrigatória de cada descoberta

Para cada oportunidade identificada, apresente:

1. Projeto de origem.
2. Link do repositório.
3. Branch e commit analisados.
4. Caminho exato do arquivo.
5. Nome da função, classe ou componente.
6. Intervalo de linhas, quando disponível.
7. Descrição detalhada do funcionamento.
8. Problema que a implementação resolve.
9. Fundamento técnico da solução.
10. Possibilidade de adaptação aos nossos projetos.
11. Local provável de integração em nosso código.
12. Dependências necessárias.
13. Benefícios potenciais.
14. Limitações e riscos.
15. Complexidade de implementação.
16. Compatibilidade arquitetural.
17. Restrições de licenciamento.
18. Proposta de teste e validação.

Separe rigorosamente fatos comprovados pelo código, resultados publicados, inferências técnicas e hipóteses ainda não testadas.

Não invente ganhos percentuais de desempenho.

## 7. Classificação das oportunidades

Classifique cada descoberta em uma ou mais categorias:

- Aproveitamento imediato.
- Adaptação simples.
- Adaptação intermediária.
- Adaptação complexa.
- Otimização microarquitetural.
- Otimização estrutural.
- Redução de overhead.
- Redução de consumo de memória.
- Ganho potencial de FPS reais.
- Melhoria de frame pacing e 1% low.
- Melhoria de estabilidade.
- Melhoria de compatibilidade.
- Ferramenta de diagnóstico.
- Nova linha de pesquisa experimental.

Atribua prioridades P0, P1, P2, P3 ou P4, considerando impacto potencial, evidência disponível, esforço de implementação e risco de regressão.

## 8. Relatório final

Produza um relatório técnico abrangente contendo:

- Inventário completo dos projetos investigados.
- Histórico de evolução tecnológica de cada projeto.
- Principais avanços obtidos até o momento.
- Matriz comparativa das tecnologias.
- Catálogo completo de descobertas aproveitáveis.
- Análise molecular das implementações mais promissoras.
- Identificação de soluções complementares que possam ser combinadas.
- Lista de oportunidades já implementadas em nossos projetos.
- Lista de oportunidades ainda não exploradas.
- Plano de pesquisa e experimentação.
- Roadmap de implementação por prioridade.
- Propostas individuais de benchmarks e testes de regressão.
- Registro de arquivos, repositórios e componentes que não puderam ser analisados, com suas respectivas justificativas.

Mantenha um registro persistente do progresso da investigação, permitindo sua retomada caso haja interrupções ou limitações de contexto.

## 9. Regras fundamentais

Não modifique, integre ou substitua nenhuma parte do nosso código nesta etapa.

Não copie indiscriminadamente implementações de terceiros. Verifique licenciamento, autoria e possibilidade de adaptação independente.

Não execute código externo desconhecido sem inspeção prévia.

Não considere uma hipótese de desempenho como comprovada sem evidências experimentais.

As futuras propostas de otimização deverão seguir nosso protocolo de validação, preservando a correção funcional e avaliando FPS reais (q/s), 1% low, p99, frame pacing e regressões.

Não encerre a investigação ao encontrar as primeiras soluções promissoras. Continue até esgotar as fontes acessíveis, estabelecendo a cobertura efetiva da análise.

**Quero uma investigação horizontal de todos os projetos e vertical até o menor nível de implementação. Nenhuma descoberta tecnicamente relevante deve ser descartada por parecer pequena, indireta ou inicialmente incompatível.**

Nosso objetivo é transformar o conhecimento acumulado por toda essa comunidade de desenvolvedores em um mapa de oportunidades tecnológicas para a evolução dos nossos próprios projetos.
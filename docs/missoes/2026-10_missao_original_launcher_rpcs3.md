# PROJETO: GOW3 PS3 PC — Runtime especializado para Windows

Você será meu engenheiro-chefe de software, especialista em C++, emulação de PlayStation 3, arquitetura Cell/PowerPC, LLVM, Vulkan, DirectX 12 e otimização de jogos.

## OBJETIVO PRINCIPAL

Desenvolver um aplicativo independente para Windows 10/11, especializado em executar God of War III, versão original de PlayStation 3, utilizando como base o código-fonte aberto do RPCS3.

O projeto será inspirado no God of War III Remastered PC de Felipe Prado, mas adaptado à arquitetura do PlayStation 3.

A intenção não é criar um emulador genérico, e sim um runtime especializado em um único jogo, eliminando componentes desnecessários e otimizando CPU, GPU, shaders, memória, controles e interface.

Não prometa execução nativa direta do código PowerPC em x86-64. Preserve a recompilação dinâmica ou outra tradução de instruções tecnicamente necessária.

## REPOSITÓRIOS DE REFERÊNCIA

1. https://github.com/RPCS3/rpcs3
2. https://github.com/FelipePrado0/gow3_pc

Estude a arquitetura de ambos antes de implementar alterações.

## REGRAS DE LEGALIDADE

- Utilizar apenas código aberto com licenças compatíveis.
- Respeitar integralmente a GPL-2.0 e as licenças dos componentes incorporados.
- Preservar créditos, avisos de copyright e disponibilizar o código-fonte correspondente às distribuições, conforme exigido pelas licenças.
- Não incorporar arquivos comerciais do jogo, firmware proprietário ou chaves criptográficas.
- Não implementar mecanismos para contornar DRM ou proteção de acesso.
- Solicitar que o usuário forneça seus próprios arquivos obtidos licitamente.
- Não redistribuir músicas, texturas, vídeos, executáveis ou outros conteúdos protegidos da Sony.
- Manter o projeto independente, sem sugerir afiliação oficial com Sony ou Santa Monica Studio.
- Em caso de dúvida sobre licença, documentar o problema e não incorporar o componente até sua verificação.

## FASE 1 — ESTUDO DO CÓDIGO-FONTE

Faça uma auditoria do RPCS3 e identifique:

1. Módulos de recompilação PPU e SPU.
2. Integração com LLVM.
3. Emulação e sincronização do processador Cell.
4. Renderização RSX com Vulkan.
5. Gerenciamento de memória.
6. Compilação e armazenamento de shaders.
7. Áudio e controles.
8. Sistema de arquivos e salvamentos.
9. Dependências de firmware e serviços de sistema.
10. Configurações específicas de God of War III.

Produza um relatório distinguindo quais módulos podem ser reutilizados, quais podem ser simplificados e quais são obrigatórios.

Não remova componentes apenas por parecerem desnecessários: primeiro demonstre que não são utilizados.

## FASE 2 — PRIMEIRO PROTÓTIPO

Crie um fork funcional do RPCS3, inicialmente preservando seus componentes de emulação.

Desenvolva um launcher independente chamado GOW3 PS3 PC.

O launcher deverá:

- Detectar automaticamente os requisitos do computador.
- Permitir selecionar a pasta de instalação do jogo.
- Verificar a integridade dos arquivos necessários.
- Apresentar configurações específicas para God of War III.
- Iniciar diretamente o jogo.
- Manter salvamentos e configurações separados.
- Exibir logs e mensagens de erro compreensíveis.

O objetivo inicial é conseguir executar God of War III com a mesma compatibilidade da versão original do RPCS3.

Não reescreva o emulador nesta fase.

## FASE 3 — OTIMIZAÇÕES DE CPU

Estudar e implementar, quando tecnicamente viáveis:

- Perfis especializados de PPU e SPU.
- Cache persistente de código recompilado.
- Melhor distribuição de tarefas entre núcleos.
- Redução de sincronizações desnecessárias.
- Otimizações específicas para Ryzen Z2 Extreme e Intel Core Ultra.
- Melhor aproveitamento de processadores com muitos núcleos.

Toda otimização deverá ser comparada com o RPCS3 original, verificando desempenho e estabilidade.

## FASE 4 — SISTEMA GRÁFICO

Utilizar inicialmente o backend Vulkan do RPCS3.

Criar uma interface gráfica com:

- Resolução interna de 720p, 900p, 1080p, 1440p e 4K, quando suportadas.
- Escalonamento para a resolução da tela.
- FSR espacial, quando compatível.
- RCAS para nitidez.
- Filtragem anisotrópica.
- VSync.
- Limitação de FPS.
- Compilação e cache de shaders.
- Monitoramento de VRAM.
- Diagnóstico de travamentos por compilação.

Investigar FSR 3, FSR 4, DLSS e XeSS, mas não anunciar suporte até existir integração funcional e compatibilidade técnica comprovada.

## FASE 5 — INTERFACE E CONTROLES

Desenvolver launcher moderno com as abas:

HOME — iniciar o jogo e visualizar o estado da instalação.

GRAPHICS — resolução, Vulkan, escalonamento, filtros e nitidez.

PERFORMANCE — CPU, SPU, FPS, cache e desempenho.

CONTROLS — Xbox, DualSense, controles genéricos e teclado.

ADVANCED — logs, diagnóstico, cache e configurações experimentais.

Implementar interface interna de desempenho usando Dear ImGui, se viável.

## FASE 6 — DESEMPENHO E COMPATIBILIDADE

O projeto deverá ser testado prioritariamente em:

- AMD Ryzen Z2 Extreme.
- Intel Core Ultra.
- GPUs AMD Radeon integradas.
- NVIDIA RTX 4090M externa via USB4/Thunderbolt.
- Windows 11.

Metas:

1. Manter compatibilidade com a versão original do jogo.
2. Melhorar estabilidade e tempos de carregamento.
3. Reduzir travamentos associados à compilação de shaders.
4. Buscar 60 FPS estáveis quando o hardware e o jogo permitirem.
5. Investigar patches de FPS superiores, sem comprometer física, animações ou progressão.

Nunca falsificar resultados ou declarar desempenho não testado.

## FASE 7 — TESTES

Criar testes automatizados e documentação para:

- Compilação do projeto.
- Inicialização.
- Reconhecimento dos arquivos do jogo.
- Carregamento de configurações.
- Integridade dos salvamentos.
- Cache de shaders.
- Detecção de GPU.
- Comparação de desempenho.
- Regressões de áudio e vídeo.

## METODOLOGIA OBRIGATÓRIA

Trabalhe em etapas pequenas, mantendo sempre uma versão compilável.

Antes de cada alteração, explique:

1. O problema identificado.
2. Os arquivos envolvidos.
3. A solução proposta.
4. Os riscos.
5. Como validar o resultado.

Após cada alteração, compile, execute os testes disponíveis e registre o resultado real.

Não invente APIs, funções, arquivos ou recursos inexistentes.

Não afirme que uma função foi testada se não houve execução efetiva.

## PRIMEIRA ENTREGA

Comece exclusivamente pela auditoria técnica dos dois repositórios.

Entregue:

1. Comparação das arquiteturas PS3 e PS4.
2. Mapa dos componentes relevantes do RPCS3.
3. Análise de viabilidade do runtime especializado.
4. Riscos técnicos e jurídicos.
5. Estrutura proposta das pastas.
6. Plano de desenvolvimento por etapas.
7. Primeira tarefa de implementação que possa ser compilada e validada.

Depois da auditoria, implemente o primeiro protótipo do launcher e integre-o ao RPCS3 sem comprometer sua funcionalidade existente.

**OBJETIVO FINAL: um aplicativo Windows especializado em God of War III de PS3, com interface moderna, otimizações próprias e código aberto, preservando a legalidade e a compatibilidade do jogo.**
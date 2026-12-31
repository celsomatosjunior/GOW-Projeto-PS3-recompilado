# GOW3 nativo: inventário, fontes e cobertura da investigação

**Data:** 27/12/2026. Acompanha `GOW3_pacote_recompilacao_IA_local.md`.

## 1. Recursos da sessão

- 2 CPUs, 7 GB de RAM, 60 GB livres. Área de trabalho temporária: pode ser descartada.
- GitHub acessível pelo shell. `git.magicbean.dev` bloqueado no shell.
- Documentos do Projeto "God of War": leitura e escrita.
- Recebidos: `Resumo_GOW.docx`, a missão e `Vodka - 0.9.2.zip`.

## 2. Identidade confirmada

| Projeto | O que é | Base | Licença | Situação |
|---|---|---|---|---|
| Longshot | *Ocarina of Time*, versão Switch 2, para Windows e Linux | ARM64 traduzido; continua o Hookshot | GPL-3.0-or-later | v4.3.1. As duas páginas citadas na missão tratam do **mesmo** projeto. `main` em `150ebe84bc3512b9b3f46200a1fa2eb2fa226eeb` |
| Hookshot | O mesmo jogo; origem da linhagem | ARM64 → C; derivado do mkw-recomp | GPL-3.0 | Repositório fora do ar. A imprensa relata retirada pela Nintendo em novembro |
| Project ReLink | O mesmo jogo; declara derivar do Longshot e do Hookshot | ARM64 → LLVM IR | GPL-3.0-or-later | Lido |
| HeyListen | O mesmo jogo; fork do Hookshot | ARM64 → C | GPL-3.0-or-later, com termos adicionais | Lido |
| NX2navi | O mesmo jogo, linhagem separada | ARM64 | MIT na base; adições reservadas | Encerrado; continua como Triforce |
| Ocarina Recomp | O mesmo jogo, em português | ARM64 → C | GPL-3.0 e MIT | Recomenda o Hookshot |
| Zelda 64: Recompiled | *Majora's Mask* de N64 | N64Recomp (MIPS) | GPL-3.0 | Outra base |
| Ship of Harkinian | *Ocarina of Time* de N64 | Descompilação, não recompilação | Não conferida | Outra base |

**Conclusão:** Longshot e Hookshot não têm relação com o N64Recomp. São ARM64, ordem de bytes igual à do PC e sem SPUs. Nada do tradutor deles serve ao Cell. O que se aproveita é método de medida e organização do trabalho da GPU.

## 3. Cobertura real

"Lido" significa os componentes citados, não o repositório inteiro.

| Nível | Projeto e commit | O que foi examinado | Não examinado |
|---|---|---|---|
| 1 | sp00nznet/ps3recomp `e85647a33ce5f9391788f0e3f52ab395a7fe6a89` | 471 commits desde a base do GOW3, filtrados pelo título; 9 abertos em detalhe | Metal, áudio, rede |
| 1 | JonathanDC64/ps3recomp `892f8ddd6c3be82d2e1f6e520a9808b7426fb29d` | DMA, coerência, `usleep`, HLE, sondas, regiões; ~20 commits | Renderizadores próprios |
| 1 | JonathanDC64/DemonsSoulsRecomp `5dad9e7ae72250fc80b5b3daab64bb7c665c7042` | Documentos 48, 58, 61, 63, 66–68, 72, 77, 78, 80, 83, 93, 94, 96, 99, 109, em parte truncados | Demais documentos |
| 1 | hedge-dev/XenonRecomp `ddd128bcca99fe8bfbb99bea583c972351fa6ace` | Opções de registradores, reservas, VMX | Testes |
| 1 | rexglue/rexglue-sdk `62ca06cdb403dcd7c3b87407d8295d6ec90d5e60` | Geração de código, pilha, memória compartilhada | Núcleo do sistema, áudio |
| 1 | ran-j/PS2Recomp `d21b8ac6cdb50e76e9f5417619cc07d5b4b4dac9` | Unidade vetorial VU1 | GS, IOP |
| 1 | ReLink `54c76d55c8182a9eaca0db82a12c438842236038` | Arquitetura, threads, memória, divisão do envio | Mods, lado do jogo |
| 1 | HeyListen `6c31a9350f20810e7d344c69365512a4f3ecdc95` | Auditoria de desempenho, mapa de funções | Restante |
| 1 | NX2navi `5256959200d2de80123c7f08efa08c77d8b3d696`; Ocarina Recomp `406b3ae0321eff8dd083a607a8186aa56b52b873` | Só o documento de arquitetura, por busca | Código |
| 1 | gow-ascension-pc `9a4bffefb00124603d45e23cef91859847d94833` | Só a lista de patches; o GOWPS3 já o estudou | Conteúdo dos patches |
| Extra | RPCS3 `127867be7ace3eb40b2bdc0ac0b2e75bfedce18b` | 1.339 commits desde `1b336f41f`, filtrados pelo título em RSX e SPU; 10 abertos | Demais |
| 2 | Unleashed Recompiled `4d0ca156021e67ff9412d0ec3c1beb34bcee5b8a` | Pré-compilação de pipelines e apresentação, por busca | Restante |
| 2 | RT64 `d9817c68ffd7328cd0af383af124971489366e18` | README | Código |
| 2 | N64Recomp `598ce2080004a5672d604dceadbda436045307b7`; N64ModernRuntime `e4342ae030a9d94aa97a81aafd3368ed7daa74df`; Zelda64Recomp `b65c482ed672258eb684ab94a4e8c8aa662615ee` | Estrutura, README, tradutor RSP por busca | Restante |
| 2 | RecompLauncher `0ed72bb1827c3217542b5a9f3fdb5f2317ded29a` | Estrutura e documentação | Código |
| 2 | VODKA 0.9.2 (ZIP) | Notas, README, licenças, configurações, por busca | Binários, por regra da missão |

**PS2Recomp:** a VU1 roda num interpretador com cache de instruções decodificadas, e o próprio README diz que o desempenho de VU e GS é muito ruim. O GOW3 está à frente nesse ponto; nenhum princípio aproveitado.

## 4. VODKA 0.9.2

- SHA-256: `bb4f565371bb49b367df88e207271248f99be0c04724ee7358215fcceea63af9`.
- Camada de compatibilidade de Xbox Series para Windows, em D3D12. GPL-3.0.
- O ZIP **não traz código-fonte**: 2 executáveis, 8 DLLs, 98 shaders compilados com seus descritores, notas e configurações.
- Seguindo a regra da missão, não houve engenharia reversa. O repositório indicado no README não respondeu à clonagem.
- Nada foi executado. O ZIP inclui um desbloqueador de geração de quadros de terceiros. Não é útil ao GOW3.
- Princípios extraídos: acordar depois de soltar a trava, prazo único de apresentação, liberar recursos fora das travas.

## 5. Nível 3: catálogo do RecompLauncher

**Cobertura parcial.** A página lista várias centenas de projetos e a ferramenta de leitura devolve só amostras. Li títulos das quatro partes, sem lista completa. O repositório do launcher não contém o catálogo.

**Por família, com exemplos vistos:**

| Família | Exemplos | Relevância para o GOW3 |
|---|---|---|
| N64 (recompilação ou descompilação) | Banjo: Recompiled, Donkey Kong 64: Recompiled, Snap 64 Recomp, No Mercy Recomp, Starship, SpaghettiKart, Ghostship | Baixa |
| Xbox 360 | Unleashed Recompiled, Bully: Scholarship Edition | Média: PowerPC, sem SPUs |
| Switch e Switch 2 | Longshot, BotW Recompiled PLUS, LM2 Recomp | Método e GPU |
| PS4 | Bloodborne Vulkan Remaster, Uncharted for Linux | Baixa: x86 direto |
| Zelda, outros | Dusklight (*Twilight Princess*), 2 Ship 2 Harkinian (*Majora's Mask*) | Baixa. Só identificados |
| Outros *Ocarina of Time* de Switch 2 | TOoT:R, GreenKid-MV, Ocarina Reborn, Rekarina, DekuForge, Triforce | Não abertos |
| Motores reescritos de jogos de PC | OpenRCT2, OpenTTD, GZDoom, OpenRA, TRX, VCMI | Nenhuma |

**PS3, pela lista do ps3recomp:** The Simpsons Arcade Game, Tornado Outbreak, Virtua Fighter 5, Tokyo Jungle, You Don't Know Jack, Twisted Metal, flOw, inFAMOUS, inFAMOUS 2, Killzone 3, LittleBigPlanet, Yakuza: Dead Souls, God of War II HD, Ben 10 Omniverse, DBZ Budokai HD.

## 6. Fontes inacessíveis

| Fonte | Motivo |
|---|---|
| Código do Longshot | Servidor bloqueado no shell; `robots.txt` proíbe a leitura automática dos arquivos. Só a página inicial foi lida |
| Hookshot | Repositório indisponível. Não procurei cópias |
| Triforce | Não tentado; servidor próprio |
| Yakuza-Dead-Souls-EX | Repositório indisponível |
| Fonte do VODKA | Repositório indicado não respondeu |
| ps3kit e ascension-native | Privados. Não consultados |

## 7. O que ficou aberto

- **Nível 1:** os outros projetos de *Ocarina of Time* do catálogo não foram abertos. O Longshot depende de acesso; a IA local já tem um clone de 09/12 e pode olhar o que mudou em `gpu/vk`.
- **Nível 2:** RT64, Unleashed e launcher tiveram leitura curta.
- **Nível 3:** inventário por amostra, não completo.

Parei porque as leituras seguintes repetiam princípios já registrados, e não por ter esgotado o catálogo.

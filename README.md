# God of War III — recompilação nativa para PC (beta em preparação)

Projeto independente de fã que transforma o código do **God of War III** de PlayStation 3 em um programa nativo de
Windows, por **recompilação estática**: o código do jogo é traduzido antecipadamente para instruções do PC, em vez de ser
emulado enquanto se joga.

Idealizado e conduzido pelo **Dr. Celso Matos Junior**, com desenvolvimento auxiliado por inteligência artificial e
construído sobre o trabalho de muitos projetos e pessoas — veja [créditos](docs/CREDITOS_E_LICENCAS.md).

> **Este repositório não contém o jogo.** Nenhum arquivo do jogo, firmware, chave, save ou executável gerado a partir do
> jogo é distribuído aqui. Cada pessoa precisa da própria cópia legal do jogo.

---

## Baixar o beta

**Em preparação.** Ainda não há versão pública para baixar. O primeiro beta será publicado nesta página, na seção
*Releases*, depois dos testes finais e da conferência das licenças. Versões antigas ou cópias encontradas em outros
lugares não são deste projeto.

---

## Onde o projeto está

| | Situação |
|---|---|
| Código do PS3 (PPU) | todo traduzido para o PC (11.482 funções) |
| O que já funciona | abertura, vídeos, menu, combate e saves, nas áreas testadas |
| Velocidade medida | **~39,5 a 39,9 quadros reais por segundo** em dois cenários pesados (Gaia), em 23/12/2026, num Ryzen 9 5950X com Radeon RX 9070 XT — [detalhes](docs/DESEMPENHO.md) |
| Meta | 60 quadros reais por segundo, sem geração de quadros |
| Campanha | testada até a Tumba de Ares; o restante ainda **não** foi testado de forma completa |
| Instalação para o público | **em preparação**: o programa vai montar o jogo no PC de cada jogador — [como vai funcionar](docs/INSTALACAO.md) |

Os números de desempenho valem para a máquina, a cena e a data indicadas. Não são garantia para outro PC.

---

## Documentação

| Documento | O que tem |
|---|---|
| [Sobre o projeto](docs/SOBRE.md) | o que é, objetivos, princípios e como o trabalho é conduzido |
| [Evolução](docs/EVOLUCAO.md) | linha do tempo, de outubro de 2026 até hoje |
| [Arquitetura](docs/ARQUITETURA.md) | como o jogo roda no PC: PPU, SPUs, SPURS, RSX e o runtime |
| [Desempenho](docs/DESEMPENHO.md) | números atuais e históricos, e como são medidos |
| [Testes e método](docs/TESTES_E_METODO.md) | como cada mudança é validada antes de entrar |
| [Tentativas descartadas](docs/TENTATIVAS_DESCARTADAS.md) | o que foi testado e não ajudou, e por quê |
| [Problemas conhecidos](docs/PROBLEMAS_CONHECIDOS.md) | travadas, limitações e o que ainda não foi testado |
| [Instalação (em preparação)](docs/INSTALACAO.md) | o fluxo planejado, requisitos e o que o jogador vai precisar |
| [Controles, saves e logs](docs/CONTROLES_SAVES_LOGS.md) | estado de cada um |
| [Próximos passos](docs/PROXIMOS_PASSOS.md) | o que falta para o beta e depois dele |
| [Créditos e licenças](docs/CREDITOS_E_LICENCAS.md) | componentes, autores, autorizações e licenças |
| [Relatar problemas](docs/RELATAR_PROBLEMAS.md) | como informar um erro sem enviar arquivos proibidos |
| [Fontes desta documentação](docs/FONTES.md) | de onde vêm os dados e o que ainda não foi registrado |

**Legenda usada nos documentos:** ✅ concluído e validado · 🧪 em teste ou experimental · 📋 planejado · ❔ não testado.

---

## Princípios

- Nada do jogo, do firmware ou de chaves é distribuído. O programa público não decifra arquivos.
- Resultados só são anunciados depois de medidos; "compila" não é o mesmo que "funciona".
- Créditos e licenças de todos os componentes de terceiros são respeitados.

## Licença

Código e documentação do projeto sob **GPL-2.0-only** ([LICENSE](LICENSE)). Componentes de terceiros mantêm as próprias
licenças — veja [créditos e licenças](docs/CREDITOS_E_LICENCAS.md).

God of War é marca da Sony Interactive Entertainment. Este é um projeto de fã, sem vínculo com a Sony ou a Santa Monica
Studio.

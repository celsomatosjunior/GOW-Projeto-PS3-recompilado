# Arquitetura

Como o God of War III roda no PC, em linguagem acessível. Nomes técnicos ficam entre parênteses para quem quiser
pesquisar.

## Visão geral

O PlayStation 3 tem um processador principal PowerPC (**PPU**) e seis coprocessadores vetoriais (**SPUs**), cada um com
256 KB de memória própria. O projeto traduz o código das duas arquiteturas para C/C++ e compila tudo para x86-64. O
sistema do console é substituído por implementações próprias do runtime (HLE), com uma exceção ligada ao firmware do
usuário. A imagem é desenhada pelo renderizador RSX do RPCS3, usado como biblioteca.

Tudo o que depende do jogo é gerado no PC de quem instala, a partir da cópia dessa pessoa.

```
 Cópia do jogo do jogador ──► tradução (PPU e SPUs) ──► dados locais ──► compilação ──► executável nativo
                                                                                          │
                              runtime (ps3recomp + ajustes do projeto) ◄──────────────────┤
                              renderizador RSX do RPCS3 (ponte) ◄─────────────────────────┘
```

## PPU (processador principal)

- Cada função do executável do jogo vira uma função C++: **11.482 funções** ✅.
- Chamadas ao sistema do console viram chamadas ao runtime do projeto.
- Nas funções mais usadas, os registradores ficam em variáveis locais, para o compilador otimizar melhor; um teste
  diferencial compara as duas versões.
- Instruções vetoriais do PPU (VMX) são convertidas para SSE com resultado idêntico; AVX2/FMA entram onde o resultado é
  exato.

## SPUs (coprocessadores)

- Os programas das SPUs — os embutidos no executável e os **módulos de trabalho** que o jogo envia às SPUs — são
  traduzidos à parte. O que ainda não foi traduzido roda num interpretador, bem mais lento.
- Código que o jogo copia para endereços variáveis da memória da SPU (independente de posição) também é traduzido.
- O tradutor reproduz o arredondamento e os limites de ponto flutuante da SPU, para a imagem sair igual.
- **Executores nativos:** o gerenciador das listas da EDGE e o da lista ModelServerPrep (wid 4, "E4") rodam em C, em vez
  do código SPU traduzido deles ✅.
- **Núcleos EDGE nativos:** funções mais pesadas da geometria (skinning, normais, iluminação, índices) reescritas à mão e
  conferidas em "modo sombra" (rodam junto com a versão traduzida e comparam o resultado) ✅. Hoje ficam só no PC de
  desenvolvimento; como distribuí-los no beta público está em análise.

## SPURS e as listas de trabalho

O jogo organiza o trabalho das SPUs em listas (workloads, identificadas por "wid"), gerenciadas pelo agendador SPURS em
duas instâncias ("principal" e "Little"):

| Lista | O que faz | SPUs ao mesmo tempo |
|---|---|---|
| EDGE (wids 8–10) | geometria | até 4 (desde 30/12/2026) |
| RenderJobs (7) | preparação da renderização | até 3 |
| BatchJobList (5) | lotes diversos | até 2 |
| ModelServerPrep (4) | preparação de modelos; cada trabalho depende do anterior | 1 |

Desde 30/12/2026, a EDGE usa uma quarta SPU ✅: o runtime monta o anel de saída que faltava e, se algo não bater, não liga a quarta SPU.

## Memória e sincronização

- A memória do PS3 é uma faixa contínua dentro do processo; as SPUs a acessam por cópias (DMA).
- Operações atômicas do PPU e das SPUs usam um lock por linha de 128 bytes.
- O PPU e as SPUs escrevem comandos para a GPU numa fila (FIFO) e se sincronizam com ela por marcadores (labels).
  Duas correções foram decisivas para a estabilidade: gravar esses marcadores dentro do lock de linha e gravar cada linha
  da fila na ordem certa.

## O que limita a velocidade hoje

Rastros de 22/12/2026, em combate: o processador principal tem folga; quem fecha cada quadro é o fim da cadeia de
trabalho das SPUs — a EDGE no início de Gaia e a ModelServerPrep (wid 4) na horda. Por isso o foco atual está em encurtar
essas cadeias. As relações podem mudar com a cena e com as otimizações.

## Gráficos

- Padrão desde 13/11/2026: o **renderizador RSX do RPCS3** (Vulkan), integrado por uma ponte adaptada do trabalho de
  Arnaldo Lima ✅.
- Envio de comandos à GPU a cada 250 desenhos, para a GPU começar antes (23/12/2026) ✅.

## A biblioteca libsre do firmware

O runtime não implementa uma fila interna do SPURS que o jogo usa. Por isso, uma biblioteca do firmware do PS3 (libsre),
obtida pelo próprio usuário, é traduzida e ligada só para essa função. Sem ela o jogo não passa da inicialização. O
firmware nunca é distribuído pelo projeto.

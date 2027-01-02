# Tentativas descartadas ou não aprovadas

Registrar o que não funcionou evita repetir trabalho e mostra por que o projeto tomou cada caminho. "Inconclusivo" quer
dizer que a medição não conseguiu separar o efeito do ruído — não que a mudança seja igual.

## Candidatos medidos e não integrados

| Candidato | Ideia | Resultado | Situação |
|---|---|---|---|
| W5, W7, W8 | formas iniciais do executor da wid 4 | sem ganho demonstrado na triagem | substituídos pela E4 (integrada) |
| pa1 | instruções vetoriais e colisão nativa | horda +0,57 q/s, Gaia −0,16 (inconclusivo) | desligado |
| C1′ | evitar o lock de linha no aviso de eventos | horda +0,45, Gaia −0,24 (neutro) | desligado |
| O2 (dezembro) | descanso só da proteção de página que não rende | horda +0,60, Gaia +0,69 (não demonstrado) | desligado |
| BK20 / BK0 | girar ou dormir ao sondar | pioram o Gaia ou os engasgos | encerrados |
| PGO refeito | novo perfil de otimização | ganho na horda com piora de fluidez no Gaia | encerrados |
| C / C2 | importar a memória de vídeo de uma vez | muito menos espera por texturas e horda mais fluida; Gaia inconclusivo | desligado |
| C3a | soltar o lock sem aviso quando nada mudou | mecanismo confirmado; efeito no jogo abaixo do detectável | desligado |
| C3 | dividir o lock global em 64 faixas | não aprovado; suspenso | desligado |
| Alocador de registradores (EDGE) | menos valores na pilha | opções geram código igual ou sem vantagem | encerrado |
| AVX-512 | mais registradores vetoriais | o processador de medição não tem | não aplicável; pode ser reavaliado em PCs com AVX-512 |
| Laço 52A4 nativo (wid 4) | trocar um laço traduzido por código nativo | exato, mas horda +0,93% e Gaia +0,77%, sem benefício demonstrado (01/01/2027) | não integrado |
| Teto de 120 quadros | limitar a taxa de quadros | inconclusivo (01/01/2027) | não integrado |

## Ideias que não ajudaram e não devem ser repetidas sem hipótese nova

| Ideia | Por quê |
|---|---|
| Opções de compilador (`-march`, `-O3`, alocadores, escalonadores) | neutras ou piores mais de uma vez |
| Afinidade de threads e uso de só um bloco de núcleos | travava a abertura; depois, neutra |
| Seis SPUs na instância principal | o renderizador caía logo na abertura |
| Outras distribuições de SPUs por lista | sem efeito ou imagem errada (a wid 4 não pode ser dividida) |
| Girar ou dormir na sondagem | tira núcleo do trabalho ou piora engasgos |
| Tirar os limites de ponto flutuante | "ganho" falso com imagem amarelada |
| Comparar base e candidato na mesma execução | viés de posição |

## Ideias de outros projetos conferidas em 27/12/2026

| Ideia | Resultado da conferência |
|---|---|
| Caminho enxuto para cópias das SPUs | teto estimado de 0,2–0,4 ms por quadro; encerrado |
| Acordar só a SPU que recebeu trabalho | 70–72% dos despertares são inúteis, mas o atraso causado é ~0,05 ms por quadro; adiado |
| Dividir o envio à GPU no fim do passe | benefício não demonstrado; encerrado |
| Marcar de uma vez páginas de memória conferidas | poucas consultas por segundo; encerrado |

# Jogo-da-Cobrinha

O clássico jogo da cobrinha, feito com HTML, CSS (e um pouco de JavaScript) puro, em um visual simples.

## Sobre o projeto

Sou estudante de curso técnico e fiz este projeto para praticar lógica de programação e desenvolvimento web.

## Funcionalidades

- Cobrinha e maçã desenhadas com quadrados
- Velocidade que aumenta a cada maçã
- Pausa e recorde salvo no navegador
- Funciona no computador e no celular

## Como executar

Abra o arquivo `index.html` no navegador. Não precisa instalar nada.

## Como jogar

| Ação | Computador | Celular |
|---|---|---|
| Mover | Setas ou WASD | Deslizar o dedo no tabuleiro |
| Pausar | Espaço ou botão | Botão |

Cada maçã vale 10 pontos. O jogo termina se a cobrinha bater na parede ou nela mesma.

## Como funciona

- A cobrinha é uma lista de posições; a primeira é a cabeça.
- A cada passo, entra uma nova cabeça e sai o fim da cauda. Ao comer, a cauda não sai, e a cobrinha cresce.
- O desenho é feito em um `<canvas>` de 20x20 casas.
- O `setTimeout` controla a velocidade.

## O que aprendi

- Usar listas para representar o corpo da cobrinha
- Desenhar no `<canvas>`
- Tratar eventos de teclado e toque
- Guardar dados com `localStorage`

## Autor

**Matheus Henry** · [GitHub](https://github.com/Not-Henry)

# Labirinto

Projeto em C que busca um caminho para levar um rato até um queijo em um labirinto.

O labirinto é representado por uma matriz. O programa calcula a distância de cada passagem livre até o queijo e usa essas distâncias para encontrar um caminho possível para o rato.

## Como funciona

- O rato pode andar uma casa por vez, na horizontal ou na vertical.
- Paredes bloqueiam a passagem.
- O programa começa pelo queijo e marca as casas livres conforme a distância até ele.
- A partir dessas marcações, é possível reconstruir um caminho até o rato.

## Arquivos de entrada

Os labirintos são representados em arquivos `.txt`:

- `R` indica a posição do rato.
- `Q` indica a posição do queijo.
- Espaços representam passagens livres.
- Outros caracteres representam paredes.

As bordas do labirinto também são consideradas paredes, então o caminho não pode sair dos limites do arquivo.

## Sobre o projeto

Atividade desenvolvida para a disciplina **Fundamentos de Programação 1**, da UTFPR. O exercício trabalha com matrizes, leitura de arquivos e busca de caminhos.

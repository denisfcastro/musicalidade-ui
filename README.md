# Musicalidade (frontend)

Jogo para treinar escalas maiores. A tela sorteia um tom e mostra duas notas: o jogador escolhe qual delas faz parte da escala. Quem travar pode abrir o gabarito e conferir as notas na ordem cromática.

As escalas são calculadas pela [musicalidade-api](https://github.com/denisfcastro/musicalidade-api), em Java e Spring Boot.

<!-- Coloque aqui um print ou GIF do jogo: ![Tela do jogo](docs/tela.png) -->

## Tecnologias

Angular 19 (standalone components), TypeScript, RxJS e CSS.

## Como rodar

Você precisa de Node.js 20 ou 22 e da API rodando em `http://localhost:8080`.

```bash
git clone https://github.com/denisfcastro/musicalidade-ui.git
cd musicalidade-ui
npm install
npm start
```

Abra `http://localhost:4200`.

## Como funciona

1. `GameComponent` sorteia um tom entre C, D, E, F, G, A e B.
2. `MusicaService` busca a escala maior desse tom na API.
3. O componente sorteia uma nota da escala e uma de fora, em posições aleatórias.
4. O acerto leva ao próximo desafio; o erro permite tentar de novo.

## Autor

Denis Ferreira · [Site](https://denisferreira.com) · [LinkedIn](https://www.linkedin.com/in/denisfcastro)

Explicação dos Arquivos do Jogo Mario Bros (p5.js)
🟨 index.html — Estrutura da página
O arquivo index.html é o ponto de partida do projeto. Ele funciona como a base estrutural da página e é o responsável por ligar todos os outros arquivos. Nele, fazemos a ligação com a biblioteca p5.js, com o código do jogo (sketch.js) e com o visual da página (style.css).

No contexto do jogo Mario Bros, o index.html é como o mapa inicial que mostra onde está tudo e chama o jogo para começar. Sem ele, o navegador não saberia o que carregar.
🟦 sketch.js — Lógica do jogo
Esse é o arquivo principal onde o jogo realmente acontece. O sketch.js é onde programamos as ações do Mario, como andar, pular, colisões, obstáculos e cenários.

Por exemplo, ao apertar a barra de espaço, o código dentro de sketch.js faz o Mario pular. É aqui que definimos a posição dele, o movimento, a gravidade e todos os elementos que tornam o jogo interativo. Ele é o cérebro do jogo.
🟩 style.css — Visual da página
O style.css cuida do estilo visual da página onde o jogo está rodando. Ele não altera a jogabilidade, mas melhora a aparência geral.

Por exemplo, podemos usar o style.css para deixar o fundo preto, colocar o título centralizado com uma fonte retrô, adicionar bordas ao redor do canvas (a tela do jogo), e tornar tudo mais bonito e organizado.

No jogo do Mario, esse arquivo seria como a decoração do cenário — não muda a jogabilidade, mas deixa tudo com a cara do universo Mario.

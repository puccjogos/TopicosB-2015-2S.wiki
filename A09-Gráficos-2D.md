Quando falamos em gráficos 2D, estamos falando de imagens que existem em duas dimensões, ou seja, em um plano horizontal e vertical. O nome mais comum para esse tipo de imagem em jogos é **sprite**. Na Unity, todo objeto tem uma posição tri-dimensional, mas no caso de sprites e imagens 2D, a componente z funciona apenas comom uma forma de ordenar a profundidade das camadas de objeto, sem afetar o funcionamento interno das imagens.

### Usando sprites

São imagens raster, ou seja, uma matriz de pixels com informações de cor, exibidas no jogo como parte de um objeto. Na Unity, Sprites são objetos criados a partir de uma imagem, depois de definirmos usa escala em pixels -> metro, suas bordas e seu pivô.

O componente que usamos para exibir sprites é o `SpriteRenderer`. Nele, podemos definir uma cor para pintar o sprite, assim como alterar que imagem está sendo exibida em um determinado momento. É usando essa possibilidade de trocar de imagens que podemos criar animações do estilo spritesheet.

#### Spritesheets

Nesse estilo de animação, cada quadro está desenhado previamente, em sequência. Para definir uma animação é preciso avisar quais quadros ou frames devem ser exibidos em sequência e em qual velocidade.

![Exemplo de spritesheet](https://raw.githubusercontent.com/enricllagostera/AprendendoUnity/master/Exemplo_Graficos2D/Imagens/Player/p1_spritesheet.png)

Para criar um objeto animado a partir de uma spritesheet temos que, primeiro, separar cada frame em um sprite diferente, usando o [`Sprite Editor`](http://unity3d.com/pt/learn/tutorials/modules/beginner/2d/sprite-editor). Depois, temos de criar um objeto com um `SpriteRenderer` e um `Animator`, para que possamos criar animações alterando qual sprite o renderer está mostrando. Abrimos então a janela `Animation` e arrastamos os sprites que compõem a animação em questão da janela de projeto para dentro da Animation, criando assim um sprite por quadro de animação.

[Exemplo de criação de animação por spritesheet aqui](https://www.youtube.com/watch?v=4qE8cuHI93c#t=1569).

#### Animação modular

Sprites nem sempre estão organizados em spritesheets. Eles também podem formar atlas, ou seja, ter cada parte de um objeto maior separada dentro de uma imagem, para depois ser montado em um objeto único dentro da Unity. Com isso, podemos criar o que chamamos de animação modular.

![Sprite editor com um atlas](https://raw.githubusercontent.com/enricllagostera/AprendendoUnity/635634522964f7a2e4f88c2b0ff6d395d1ddd7c1/Imagens/SpriteEditor.png)

Para fazer isso, criamos um `GameObject` pai, com as partes que desejamos animar como filhas dele, e adicionamos um componetne `Animator`. Depois, podemos acessar a janela `Animation`, onde criar um novo clipe de animação. Depois de criado o clipe, podemos apertar gravar e alterar posições, rotações e escala de cada parte em quadros diferentes, criando sequências de movimentos.

Aqui está um [vídeo com exemplo de criação de animação modular](https://www.youtube.com/watch?v=4qE8cuHI93c#t=234) dentro da Unity.

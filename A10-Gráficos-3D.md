Com o objetivo de replicar, simular e explorar as relações espaciais da realidade, jogos usam representações tridimensionais. Várias tecnologias e abordagens técnicas são usadas, como [voxels](http://en.wikipedia.org/wiki/Voxel) e [malhas de polígonos](http://en.wikipedia.org/wiki/Polygon_mesh), a mais utilizada atualmente.

Em [malhas poligonais](http://pt.wikipedia.org/wiki/Malha_poligonal), objetos tridimensionais são representados como *vértices* (vertex), ou seja, pontos, conectados por *linhas* (edges), formando superfícies ou *faces*. O polígono mais utilizado é o triângulo, pois com apenas 3 vértices é possível definir uma face. Com um conjunto suficientemente grande de vérticies e polígonos, conseguimos representar objetos bastante detalhados mesmo que "simplificados" como triângulos. Quanto mais polígonos, mais detalhes são possíveis (high poly).

### Espaços

Para criar uma realidade tri-dimensional, jogos utilizam diversas formas de representar espaços. 

Primeiro, o **espaço do modelo 3D**. Nesse sistema de coordenadas, cada vértice e cada triângulo tem sua posição relativa à origem, ou **pivô**, do modelo. Normalmente esse pivô está no centro de um modelo ou, no caso de humanóides, na sua base, entre os pés.

Segundo, o **espaço do mundo do jogo**. Nessa representação de espaço, cada objeto recebe uma posição, uma rotação e uma escala, e essas informações são usadas, em conjunto com os dados da mesh do modelo, para definir o estado de um objeto no mundo do jogo. Com isso, conseguimos representar diversas cópias de um mesmo objeto em vários lugares, direções e tamanhos diferentes a partir de um único modelo. 

Com as informações do espaço do mundo, nós sabemos comoe stá o estado do jogo, posição de personagens e cenários, mas não sabemos como eles devem ser mostrados apra o jogador. Para isso é necessário definir mais uma representação do espaço, dessa vez relativo à **câmera e sua projeção**. Nessa representação de espaço, a posição de cada objeto é definida a partir da posição e rotação da câmera, e essas informações são usadas na hora de criar uma projeção 2D do mundo para exibir na tela.

Como a maioria das telas são bi-dimensionais, temos que encontrar uma forma de "simplificar" o mundo 3D a partir do ponto de vista da câmera. Chamamos esse processo de **projeção**, e uma boa analogia é a da fotografia ou desenho de observação. As duas principais projeções utilizadas em jogos são:

+ **Ortográfica :** todos objetos têm aparência proporcional a seu tamanho, independentemente de sua distância da câmera.
+ **Perspectiva :** objetos têm aparência diferente dependendo de sua distância em relação a câmera. Esse tipo de projeção lembra a da câmera fotográfica ou de vídeo e tem uma propriedade importante em seu campo de visão (field of view), que define o ângulo desse ponto de vista (quanto maior esse valor, mais espaço é visível a partir de um único ponto).

### Texturas

Por enquanto, vimos apenas como desenhar a forma, ou seja, o volume de um objeto 3D. Para enxergá-los como objetos sólidos e não apenas conjuntos de retas e pontos, precisamos preencher suas faces com cor. Precisamos definir, para cada face, com que cor pintar cada pixel visível. Usamos para isso texturas que são aplicadas sobre um modelo.

Para relacionar um modelo 3D feito de vértices commuma textura 2D feita de pixels, usamos uma técnica chamada **[UV-mapping ou unwrap](http://en.wikipedia.org/wiki/UV_mapping)**. Nessa técnica, cada vérice do modelo 3D é associado a uma coordenada em uma textura e a face formada pelos pontos é aplicada sobre o modelo. Essa etapa de mapeamento é feita em ferramentas externas a Unity, como o Maya ou Blender. Na Unity, finalziamos esse processo aplicando um **material** com uma textura sobre um modelo. A informação sobre cada vértice está guardada no próprio modelo, então ao apenas trocar a imagem da textura, podemos aplciar cores diferentes em um modelo.

![Exemplo de wrapping](http://upload.wikimedia.org/wikipedia/commons/0/04/UVMapping.png)

### Luzes e lightmapping

A cor de cada parte de um objeto não é definida apenas pela sua textura, mas também por como essa parte do modelo está sendo iluminada e sua interação com a luz. Para isso, utilizamos alguns tipos de luz que podem ser aplicados a uma cena.

**Ambiente (Ambient Light) :** uma luz que é aplicada por igual em todos os objetos de uma cena, independente de sua orientação ou posição no mundo. É utilziada apra definir uma base de cor geral.

**Direcional (Directional Light) :** uma luz aplicada em toda a cena, independente de sua posiçaõ no mundo. Diferente da luz ambiente, essa luz tem uma direção, então afeta faces de forma diversa de acordo com sua orientação em relaçao ao ângulo da luz.

**Pontual (Point Light) :** emite luz a partir de uma posição em todas as direções. Dessa forma, parece com uma lâmpada simples. Esse tipo de luz ilumina apenas uma área da cena, restrita por um *raio*.

**Spotlight :** parecida com a luz pontual, mas a luz é emitida com uma limitação de direção de forma cônica, como uma lanterna. Esse ângulo pode ser controlado e o formato desse cone pode ser alterado usando uma textura.

O que é [lightmapping](http://pt.wikipedia.org/wiki/Lightmap)? é uma tecnologia que permite alcançar um visual mais elaborado apra a iluminação de uma cena. Para isso, a interação entre todas as luzes e todos os objetos estáticos da cena é pré-calculada e guardada em texturas, pintadas sobre os objetos durante a execução do jogo. Assim, cenas com iluminação elaborada podem ser usadas, sem o custo de performance que ocorreria se fosse a luz fosse calculada durante a partida.

### Shaders

Shader é o nome dado ao programa que roda na placa gráfica e que determina como as informações de luz, volume e material dos objetos serão desenhadas na tela.

![Exemplo de normal mapping.](https://upload.wikimedia.org/wikipedia/commons/3/36/Normal_map_example.png)

![Exemplos de efeitos de shader](http://www.nvidia.com/docs/IO/91797/model_comparision.jpg)

[Artigo sobre Tessellation na Unity 5.](http://docs.unity3d.com/Manual/SL-SurfaceShaderTessellation.html)
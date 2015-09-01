Aula do dia 02/09.

---
## Unity

Quando falamos em **Unity** (wiki [em PT-BR](http://pt.wikipedia.org/wiki/Unity) e [em ENG](http://en.wikipedia.org/wiki/Unity_(game_engine))), normalmente nos referimos a duas coisas próximas, mas diferentes. Primeiro, a **engine** (ou [motor de jogos](http://pt.wikipedia.org/wiki/Motor_de_jogo)) e, segundo, o **editor** usado para criação de jogos nessa engine.

### Engine

> Motor de jogo, também conhecido pelo termo em inglês, game engine, ou simplesmente engine, é um programa de computador e/ou conjunto de bibliotecas, para simplificar e abstrair o desenvolvimento de jogos eletrônicos. - [Wikipédia](http://pt.wikipedia.org/wiki/Motor_de_jogo)

Esse objetivo de simplificar e abstrair o desenvolvimento de jogos pode ser entendido como uma forma de evitar que as pessoas tenham que re-inventar a roda, ou seja, solucionar os mesmos problemas repetidas vezes desde o início. Exemplos de problemas comuns no desenvolvimento de jogos são: renderizar gráficos, tratar entradas do jogador, controlar som e animações, etc.

Cada engine realiza esses objetivos tentando alcançar algum foco principal. Algumas, como a [CryEngine (trailer)](https://www.youtube.com/watch?v=6B02i1AaQms), são votladas para gráficos realistas de alto desemopenho e sofisticação. A Unity tem como principal vantagem o seu foco em **desenvolvimento multi-plataforma**, de forma que uma equipe pequena possa publicar jogos em diversos dispositivos e mercados com o mínimo de re-trabalho.

As diferentes partes que compõem uma engine de jogos podem ser abertas ou fechadas, ou seja, acessíveis a modificações por outros desenvolvedores. Alguns exemplos de bibliotecas / engines abertas são [Phaser](http://phaser.io) e [Flixel](http://flixel.org). Outro ponto interessante é que engines às vezes utilizam *plugins*, componentes complementares a programas já existentes, para facilitar sua distribuição pública, como no caso do Flash Player para arquivos .swf ou o Unity Web Player.

### Editor

Os editores usados quando desenvolvendo em Unity são dois: o próprio editor visual e a [IDE (ambiente de desenvolvimento integrado)](http://pt.wikipedia.org/wiki/Ambiente_de_Desenvolvimento_Integrado) chamada **MonoDevelop**, que vem junto com o download do editor visual (e cujo uso é opcional).

O editor da Unity é onde as diferentes formas de mídia e materiais usados no desenvolvimento de jogos são combinados. O editor tem uma série de funcionalidades para importar e gerenciar materiais diversos, desde arquivos de som e vídeo até modelos 3D e scripts em linguagens de programação diversas (C#, UnityScript / JavaScript e Boo). É no editor também que está o compilador de código, que transforma o código e a cena, editáveis e compreensíveis para seres humanos, em instruções de máquina para diversos dispositivos.

#### Prototipagem rápida

Um aspecto essencial para o sucesso da Unity é seu foco em permitir a prototipagem rápida de cenas, assim como a parametrização em *runtime*, ou seja, a mudança de valores enquanto o jogo está sendo executado. Com esse tipo de alteração rápida, fica fácil  para desenvolvedores experimentarem com uma variedade de opções sem perder tempo ou muito esforço preparando testes.

#### Extensibilidade

Uma das características mais importantes do editor da Unity em relação a outras ferramentas é o seu design que permite que novas funcionalidades sejam facilmente adicionadas ao editor. Essa extensibilidade, em conjunto com a Asset Store, um mercado aberto de plugins e extensões para o editor, ajudou com que a ferramenta aos poucos incorporasse mais e mais funcionalidades, ao mesmo tempo em que incentivou desenvolvedores a criarem soluções dentro da Unity. Mais informações sobre como extender o editor da Unity [podem ser encontradas aqui](http://docs.unity3d.com/Manual/ExtendingTheEditor.html).

### Como é o editor?

A área  de  trabalho  da Unity é  composta  de  várias  janelas  chamadas  **views**,  cada  uma  com  um  propósito  específico. Os principais elementos da interface do editor da Unity são os seguintes: a barra de ferramentas (`Toolbar`), a janela de hierarquia (`Hierarchy`), a janela de projeto (`Project`), o inspetor (`Inspector`), a janela de cena (`Scene`) e a janela de jogo (`Game`).

![Guia de elementos de interface](http://docs.unity3d.com/uploads/Main/Editor-Breakdown.png)

#### Barra de ferramentas

![](http://docs.unity3d.com/uploads/Main/Editor-Toolbar.png)

Os quatro botões mais à esquerda controlam o modo de interação com a `Scene`, movendo a câmera de visualização (mão), os objetos na cena (setas), rotacionando objetos (setas curvas) e escalando objetos (quadro com setas). Essas operaões podem ser acessadas por teclas de atalho (Q, W, E, R).

![](http://docs.unity3d.com/uploads/Main/TransformGizmo35.png)

Já o botão de `Pivot / Center` troca a âncora em que as ferramentas se atrelam, alternando entre o pivô de um objeto e seu centro. O botão a sua direita controla a qual espaço o gizmo (setas coloridas indicando os eixos de direção de um objeto) se refere, local ou global.

Finalmente, os botões ao centro controlam a execução da cena, podendo iniciar, pausar ou avançar frame a frame a execução.

### Painéis

#### Hierarquia (Hierarchy)

> A janela Hierarchy exibe todos os elementos da cena que encontram‐se na cena que se está editando. Além disso, nessa janela podemos organizar e visualizar a hierarquia de composição entre os vários objetos que compõem a cena. (Passos et al., 2009)

#### Projeto (Project)

> A janela Project é a interface para manipulação e organização dos vários arquivos (Assets) que compõem um projeto tais como scripts, modelos, texturas, efeitos de áudio e Prefabs (...). A estrutura exibida na janela Project é correspondente à sub‐pasta Assets dentro da pasta do projeto no sistema de arquivos do computador. Recomenda‐se que a manipulação de sua estrutura e conteúdo seja efetuada somente dentro da Unity, a fim de manter a integridade dos metadados que são associados a estes elementos (Passos et al., 2009).

#### Cena (Scene)

A cena, ou `Scene`, é onde você interage com objetos do jogo, alterando sua posição, rotação e escala, assim como arrastando novos assets, objetos e componentes para a cena. Esses objetos incluem a câmera, jogador, terrenos, inimigos, etc.

> (Na Scene é realizada) a orientação e posicionamento desses elementos com um feedback imediato do efeito das alterações efetuadas. Nesta janela, pode‐se manipular graficamente os objetos através das opções de arrastar e soltar com o mouse. Essa manipulação é semelhante àquela de ferramentas de modelagem 3D. (Passos et al., 2009)

Para mais detalhes sobre a `Scene`, [veja o manual aqui](http://docs.unity3d.com/Manual/SceneView.html).

#### Inspetor (Inspector)

> Na janela `Inspector`, tem‐se acesso aos vários parâmetros de um objeto presente no cenário, bem como aos atributos de seus componentes (*Components*). Essa estrutura utilizada pela Unity para a composição de objetos será melhor explicada na próxima seção. Ainda na janela Inspector, pode‐se ajustar os atributos públicos (parâmetros) de cada componente, inclusive durante a execução da aplicação. (Passos et al., 2009)

#### Jogo (Game)

> A janela `Game` é responsável pela visualização da aplicação em desenvolvimento da forma
que ela será exibida quando finalizada. Nessa janela, pode‐se rapidamente ter uma prévia de
como os elementos estão se comportando dentro da aplicação. Além disso, a Unity fornece a
opção de se paralisar (botão pause) a simulação enquanto ela estiver em depuração, de forma
a possibilitar que os parâmetros dos vários elementos possam ser ajustados para
experimentação. Lembramos que o ajuste desses parâmetros não necessitam que a simulação
esteja paralisada, podendo ser alterados inclusive enquanto a simulação esteja em execução. (Passos et al., 2009)

## MonoDevelop

É a [IDE (ambiente de desenvolvimento integrado)](http://pt.wikipedia.org/wiki/Ambiente_de_Desenvolvimento_Integrado) que vem junto com o download do editor visual da Unity (e cujo uso é opcional). De forma resumida, é um editor de código-fonte que tem uma série de funcionalidades extras que facilitam o desenvolvimento.

+ Auto-completar
+ Visão de projeto
+ Sintaxe destacada
+ Integração com o editor
+ Debugging (ou execução passo-a-passo)

---
### Referências

> Passos, Erick, et al.**Tutorial: Desenvolvimento de Jogos com Unity 3D.** 2009. [Disponível aqui](https://unisalesianogames.files.wordpress.com/2011/08/tutorialunity.pdf).
Aula do dia 25/09/15.

---

Existe uma diversidade de sistemas de input para jogos digitais. No curso, vamos abordar os mais comuns e relevantes, deixando exemplos mais específicos e avançados de lado.

Na Unity, o acesso aos dispositivos de input se dá através da classe estática `Input`. Normalmente, as funções e propriedades dessa classe são verificadas durante a função-evento `Update`, para manter uma taxa de atualização frequente.

### Digitais

Este tipo de dispositivo tem dois estados: ligado ou desligado. Os dispositivos mais comuns com essas características são teclas de teclado, botões simples de gamepads e botões de mouse. 

Checando esse estado em um dado frame, sabemos se o botão está pressionado ou não. No entanto, apenas levando em conta o estado do botão no frame atual, não temos como saber se ele acabou de ser pressionado ou solto e sem essa informação fica impossível diferenciar quando essa ação começa ou termina com precisão. Isso é importante para garantir que um determinado evento ocorra apenas uma vez. Ex. Atirar apenas quando o botão for solto, ao invés de uma vez por frame.

Na Unity, acessamos esse tipo de informação sobre um botão digital através das seguintes funções, que retornam verdadeiro ou falso:

+ `Input.GetKeyDown (KeyCode tecla)` : tecla com código `tecla` acabou de ser pressionado;
+ `Input.GetKey (KeyCode tecla)` : se `tecla` estiver pressionada retorna verdadeiro, senão, falso;
+ `Input.GetKeyUp (KeyCode tecla)` : `tecla` acabou de ser solta;

Usando as funções `GetKey`, checamos os valores de teclas explícitas. No entanto, podemos definir nomes de botões mais abstratos e reutilizáveis através do uso do `InputManager` da Unity e as funções análogas `GetButtonDown (nomeBtn : string)`, `GetButton (nomeBtn : string)`, `GetButtonUp (nomeBtn : string)`. O nome do botão, assim como as teclas e inputs a que está atrelado, é definido no `InputManager`, acessível em `Edit > Project Settings > Input`.

### Analógicos

Dispositivos de input analógicos são mais precisos e dão informações com mais nuances sobre o que o jogador está fazendo. Ao invés de retornar um `boolean` sim-ou-não, eles falam *quanto* o jogador está apertando um botão / stick. Esse valor é representado por um valor que vai do negativo (esquerda / baixo) para positivo (direita / cima). 

Na Unity, isos é definido como um eixo (`axis`) no `InputManager`. É assim que podemos capturar as nuances de um stick de gamepad em nosso jogo. Combinando dois eixos (horizontal e vertical) podemos calcular o vetor da direção que nosso jogador está apontando.

```csharp
// criamos um novo vetor cujo X é igual ao input no eixo horizontal
// e cujo Z é igual ao eixo Y, o que representa uma direcao 
// no plano XZ
Vector3 direcaoJogador Vector3 = new Vector3 (
    Input.GetAxis("Horizontal"),
    0,
    Input.GetAxis("Vertical"));
```

### Gamepad

O gamepad (conhecido também como joystick, manete, controle, joypad) é geralmente uma combinação de botões digitais e analógicos. Por exemplo, no controle de XBox, encontramos 2 sticks e 2 triggers analógicos e outros 10 botões digitais. Na Unity, podemos acessar esses inputs através do `InputManager`, definindo eixos e botões. Para acessar um botão de um controle, a string que usamos é `joystick button n`, sendo *n* o número do botão desejado.

```csharp
if (Input.GetButtonDown ("joystick button 0")) {
    // se o botão acabou de ser pressionado
    // exxecuta a função abaixo
    FazAlgumaCoisa ();
}

// guarda um valor entre -1 e 1, definido como vindo 
// do Joystick Axis X no Input Manager
float direcaoX = Input.GetAxis ("Horizontal");
```

Para referência, no Windows o controle de XBox é mapeado da seguinte maneira:

![Mapeamento do controle de XBox na Unity](http://wiki.unity3d.com/images/a/a7/X360Controller2.png)

[Mais informações sobre mapeamento de gamepads podem ser encontradas aqui](http://wiki.unity3d.com/index.php?title=Xbox360Controller).

### Mouse

O mouse, assim como o gamepad, é um misto de inputs digitais, como os botões, e de outros tipos, indicando sua posição na tela. A partir dessa posição podemos descobrir se o mouse está sobre um objeto do mundo do jogo, usando funções-evento. Também podemos receber informações sobre variações nos eixos X e Y através do `InputManager`, o que nos permite criar sistemas como, por exemplo, mover uma câmera pela tela usando o movimento do mouse.

Para detectar cliques sobre objetos em cena, é importante que o objeto tenha algum tipo de `Collider` nele. Com isso, a engine sabe o volume que esse objeto tem no mundo, permitindo calcular se o cursor se sobrepõe a ele. Após garantir que temos um `Collider`, podemos criar scripts utilizando as funções-evento abaixo.


+ `OnMouseEnter` : mouse começou a ficar sobre o objeto
+ `OnMouseOver` : mouse sobre o objeto
+ `OnMouseExit` : cursor saiu do objeto
+ `OnMouseDown` : se o mouse começou a ser clicado nesse objeto
+ `OnMouseDrag` : enquanto o mouse estiver clicado sobre este objeto
+ `OnMouseUp` : se o mouse foi solto sobre esse objeto 
+ `OnMouseUpAsButton` : se o botão esquerdo foi solto sobre o mesmo botão em que foi pressionado

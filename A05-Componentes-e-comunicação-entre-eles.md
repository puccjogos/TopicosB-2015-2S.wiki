Esta aula será utilizada como referência em vários outros momentos ao longo da disciplina.

---

## Tipos de dados da Unity

Os tipos de dados acima são parte da própria linguagem `C#`. Abaixo, vamos conhecer alguns tipos de dados criados especificamente pela Unity para facilitar o desenvolvimento de jogos. 

Muitas dessas classes têm funções e propriedades *de instância*, que dependem e alteram as informações de uma instância daquela classe apenas. Elas também têm o que chamamos de funções e propriedades de classe (ou *estáticas*), que estão atreladas à definiçãod a classe em si e podem ser acessadas diretamente, sem depender de instâncias prévias. Nos exemplos abaixo será possível ver essa distinção na prática.

#### [`Vector3`](http://docs.unity3d.com/ScriptReference/Vector3.html)

É basicamente a representação numérica de uma posição ou direção em um espaço tri-dimensaional. Consiste em três `float`s, x, y e z, além de uma série de propriedades e funções para facilitar a manipulação de vetores. Exemplo abaixo.

```c#
// declaracao seguida de inicializacao
Vector3 posicao;
posicao = new Vector3 (0f, 3f, 4f);

// propriedades e funções de instância
print (posicao.x) // escreve 0 na tela
print (posicao.y) // escreve 3 na tela
print (posicao.z) // escreve 4 na tela
print (posicao.magnitude) // escreve 5 na tela
print (posicao.Normalize()) // escreve (0, 0.6f, 0.8f)

// propriedades e funções de classe / estaticas
print (Vector3.zero);  // (0,0,0) 
print (Vector3.one);  // (1,1,1)
print (Vector3.right);  // (1,0,0)
print (Vector3.up);  // (0,1,0)
print (Vector3.forward);  // (0,0,1)
Vector3.Cross (vetorA, vetorB); // calcula o produto vetorial entre dois vetores
```

#### [`Color`](http://docs.unity3d.com/ScriptReference/Color.html)

É a representação numérica de uma cor no espaço RGB. Cores na tela do computador são representadas pelo seu valor em vermelho (r), verde (g) e azul (b). Um outro canal de informação, chamado de *alfa ou alpha*, é usado para representar transparência. Na Unity, os valores de cada um dos componentes são um `float` que varia de 0 a 1.

```c#
// cria nova cor. se alfa não for definido, será opaco
Color verdeEscuro = new Color (0f, 0.25f, 0f);
Color vermelhoEscuroTransparente = new Color (0.25f, 0f, 0f, 0.5f);

// propriedades de instancia
print (verdeEscuro.r); // escreve 0f
print (verdeEscuro.g); // escreve 0.25f
print (verdeEscuro.b); // escreve 0f
print (verdeEscuro.a); // escreve 1f

// propriedades de classe
Color.red; // vermelho sólido (1, 0, 0, 1)
Color.red; // verde sólido (0, 1, 0, 1)
Color.red; // azul sólido (0, 0, 1, 1)
Color.clear; // transparente total (0, 0, 0, 0)

```

#### [`Quaternion`](http://docs.unity3d.com/ScriptReference/Quaternion.html)

É uma estrutura bastante compelxa internamente, que serve apra representar rotações sem que ocorra o problema chamado de [trava gimbal](http://en.wikipedia.org/wiki/Gimbal_lock), em que um eixo "gruda" em outro e informação é perdida. Para definir rotações, dizemos quantos graus em cada eixo (x, y e z) formam essa rotação. No código, isso é feito através da propriedade `eulerAngles` e da função de classe `Quaternion.Euler()`.

```c#
// exemplo de definição de rotação
Quaternion olharParaCima45Graus = Quaternion.Euler( -45f, 0f, 0f );

// a propriedade rotation do transform é um Quaternion
// aqui, ela recebe um novo Quaternion com uma rotacao
// entre a atual e a identidade (neutra)
transform.rotation = Quaternion.RotateTowards (transform.rotation, Quaternion.identity, 10f);
``` 

#### [`Mathf`](http://docs.unity3d.com/ScriptReference/Mathf.html)

Esta classe é uma certa exceção em relação às classes anteriores. Ela é completamente estática e sua principal funcionalidade é dar acesso a uma grande biblioteca de funções matemáticas bastante úteis. Aqui estão alguns exemplos.

```c#
// todas as funcoes e propriedades sao estaticas
Mathf.Sin( x); // Computes the sine of x Mathf.Cos( x); // .Tan(), .Asin(), .Acos(), & .Atan() are also available
print( Mathf.PI); // 3.141593;
Mathf.Min( 2, 3, 1 ); // 1, o menor de 3 números (float ou int) 
Mathf.Max( 2, 3, 1 ); // 3, o maior de 3 números (float ou int) 
Mathf.Round( 1.75f ); // 2, arredonda para inteiro mais próximo 
Mathf.Ceil( 1.75f ); // 2, arredonda para cima Mathf.Floor( 1.75f ); // 1, arredonda para baixo
``` 

#### [`GameObject`](http://docs.unity3d.com/ScriptReference/GameObject.html)

É a classe-base de todos os objetos em cenas da Unity. Tudo que você vê na tela é uma derivação desta classe. `GameObject` podem ter referências a vários **componentes**, incluindo todos descritos mais adiante. Abaixo estão alguns exemplos de variáveis e funções.

```c#
GameObject gObj = new GameObject("meuGO"); // cria um GO chamado meuObj 
print (gObj.name); // meuGO, o nome do GameObject gObj 
Transform trans = gObj.GetComponent<Transform >(); // trans será uma referência ao componente Transform do gObj
Transform trans2 = gObj.transform; // um atalho para o mesmo Transform
gObj.SetActive(false); // Desliga gObj, deixando-o invisível

// funções de classe / estaticas
GameObject.Find("meuGO"); // procura um GO pror nome e retorna uma referencia
```

O método `GetComponent<>()` é muito importante. Através dele, podemos acessar qualquer componente, inclusive os criados por nós, que estejam atrelados a esta instância de `GameObject`. O tipo do componente que queremos acessar é colocado entre a `<____>`, como no exemplo acima. 

## Componentes

Além dos tipos de dados vistos acima, é interessante já ter uma ideia de quais tipos de componentes podemos utilizar na Unity. Os componentes de um objeto podem ser visualizados no painel *Inspector* quando selecionamos esse objeto no painel *Hierarchy* ou na *Scene*. Esta é apenas uma primeira introdução e cada um destes componentes será explicado em mais detalhe adiante. Todo component é derivado de uma classe-pai [Component](http://docs.unity3d.com/ScriptReference/Component.html).

### Transform

![](http://docs.unity3d.com/uploads/Main/TransformExample1.png)

Componente básico, presente em todo GameObject. Representa a posição (`Vector3`), rotação (`Quaternion`) e escala (`Vector3`) do objeto no mundo do jogo. Nele, encontramos métodos e propriedade ligados à existência do objeto no mundo do jogo. Pode ser usado como um "atalho" para o objeto no código. Veja a [documentação](http://docs.unity3d.com/ScriptReference/Transform.html) para saber mais

### Gráficos

A exibição de objetos no jogo depende de componentes que façam essa função. Isso é tratado por componentes do tipo `Renderer`, que existem tanto para gráficos 2D quanto 3D. Esses componentes contém materiais, controlam a cor e sombras de um objeto. 

Alguns exemplos de componentes deste tipo são [`MeshRenderer`](http://docs.unity3d.com/Manual/class-MeshRenderer.html) e [`SpriteRenderer`](http://docs.unity3d.com/Manual/class-SpriteRenderer.html).

### Colliders

Componentes que controlam o volume e formato da existência física de um objeto. Normalmente, são o mais simples possíveis, para melhorar a performancae da simulação. Podem ter vários formatos e são diferentes para 2D e 3D. Contém métodos e propriedades que ajudam a detectar colisões e criar triggers (eventos que só acontecem em um determinado momento). São importantes para detecção de input por mouse e toque. 

Alguns exemplos de classes deste tipo são: [`BoxCollider`](http://docs.unity3d.com/Manual/class-BoxCollider.html), [`SphereCollider`](http://docs.unity3d.com/Manual/class-SphereCollider.html), [`CapsuleCollider`](http://docs.unity3d.com/Manual/class-CapsuleCollider.html).

### Rigidbody

![](http://docs.unity3d.com/uploads/Main/Inspector-Rigidbody.png)

Componente que regula a existência doo objeto dentro da simulação de física da Unity. Existe também em uma variante 2D ([`Rigidbody2D`]()). Contém métodos e propriedades como `AddForce` e `AddExplosionForce`, além de massa, velocidade e outros. É necessário para que objetos colidam com outros objetos de forma dinâmica e detectável no código. Saiba mais lendo a [documentação](http://docs.unity3d.com/Manual/RigidbodiesOverview.html).

## Comunicação entre componentes

Ao longo do desenvolvimento de um jogo, é bastante comum ter que fazer um componente se comunicar com um ou mais componentes, no mesmo `GameObject` ou em outros. Existem diversas formas de estabelecer essa comunicação, cada uma com prós e contras que devem ser considerados quando de seu uso.

---

#### Variáveis públicas no `Inspector`

Dentro de um componente (que herda de `MonoBehavior`), quando se declara uma variável pública de algum tipo é possível estabelecer o seu valor através do `Inspector`. 

**Prós:** Essa é uma forma bastante prática e rápida de estabelecer uma conexão. Depois de preparada, chamar funções ou propriedades é simples e eficiente. Funciona para objetos que estão ou não na mesma hierarquia. 

**Contras:** Como essa conexão depende do Ìnspector`, ela depende do usuário não alterar as variáveis. Ela é bastante frágil e não existe nenhuma checagem para garantir essa conexão. 

---

#### `GetComponent<T>()` e derivados

Ao usar a função `T GetComponent<T>()` ou sua variante `T GetComponentInChildren<T>()`, você pode definir qual tipo de componente será recuperado. Essa operação percorre o objeto em que o componente está ou os seus objetos filhos (o caso do `GetComponentInChildren`) e retorna a primeira instância que encontrar do componente `T` em questão. Por isso, é importante não usar essa função dentro do `Update`. Exemplo de uso:

```csharp
void Start() {
    Rigidbody rb = GetComponent<Rigidbody>();
}

void FixedUpdate() {
    rb.AddForce(Vector3.up);
}
```

**Prós:** Depois de estabelecida a conexão, é rápida e eficiente. 

**Contras:** Depende da hierarquia de cada objeto. Não é editável no `Inspector`. Acopla os dois componentes de forma bastante forte, o que torna o código mais interdependente e menos flexível.

---

#### Mensagens

A Unity tem um sistema de mensagens que podem ser enviadas entre componentes e `GameObject`s. Cada mensagem é, na verdade, a chamada para uma função, que pode receber parâmetros opcionalmente. As principais funções relacionadas às mensagens são:

`void SendMessage("nomeFuncao")`. Envia uma mensagem para os componentes de um `GameObject`. Se algum deles tiver um componente com essa função, ela será executada.

`void BroadcastMessage("nomeFuncao")`. Envia uma mensagem para todos os filhos de um `GameObject`. Se algum deles tiver um componente com essa função, ela será executada.

`void SendMessageUpwards("nomeFuncao")`. Envia uma mensagem para os ancestrais (pai, avô, etc) de um `GameObject`. Se algum deles tiver um componente com essa função, ela será executada.

```csharp

// no componente que controla colisões
void OnCollisionEnter(){
    SendMessage("Colidiu");
}

// em outro script no mesmo GO, controlando animacao
void Colidiu () {
    anim.SetTrigger("Morreu");
}
```

**Prós:** É bastante flexível e permite que um evento seja tratado de forma diferente por vários componentes. Diminui a relação entre componentes, deixando cada funcionalidade melhor modularizada.

**Contras:** É mais lento e pode causar prejuízos de performance se usado em todos os frames de um jogo, por exemplo.

---

#### Encontrando `GameObject`s na cena

Na Unity é possível procurar por um `GameObject` que não está diretamente relacionado com outro utilizando funções estáticas da própria classe `GameObject`. Essas funções são bastante pesadas e devem ser usadas com cuidado.

`GameObject GameObject.Find("nomeGO")`. Devolve uma referência ao `GameObject` com o nome procurado.

`GameObject[] FindGameObjectsWithTag("nomeTag")`. Retorna um array com referências a todos os `GameObject`s na cena que tenham a tag. Também tem uma versão no singular.

**Prós:** Permite uma busca prática entre `GameObjects` de uma cena. Pode servir para garantir referências que independem do `Inspector`.

**Contras:** É bastante pesado. Não deve ser usado em todos os frames de um jogo.

## Referências

> Gibson, Jeremy. **Introduction to Game Design, Prototyping, and Development: From Concept to Playable Game with Unity and C#**. Pearson Education. Capítulo 19.
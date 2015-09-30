Física em jogos normalmente se refere a uma simulação simplificada controlada em boa parte pela própria engine, ou seja, por uma camada de software previamente criada. No caso da Unity, existem duas engines de física disponíveis, uma 2D, baseada na [Box2D](http://box2d.org/), e outra em 3D, chamada [PhysX](http://www.geforce.com/hardware/technology/physx). A forma de trabalhar com as duas, para nossos fins, é bastante semelhante e muitos conceitos valem para ambas as engines.

O principal tipo de física usado em jogos é a física de **corpos rígidos**, que considera que objetos não deformam ou alteram seu volume e material quando afetados por interações como colisões. Na prática, todo objeto é inquebrável e completamente rígido. Essa convenção permite simulações bastante realistas e com performance rápida, mas para alguns efeitos utiliza-se de física de corpos moles, como em tecidos e batidas de carro. Esse tipo de física está fora do escopo deste curso.

Para representar objetos físicos na Unity, utilizamos alguns componentes específicos. Abaixo está uma lista dos principais.

#### [RigidBody](http://docs.unity3d.com/Manual/class-Rigidbody.html) e [RigidBody2D](http://docs.unity3d.com/Manual/class-Rigidbody2D.html)

Componentes que marcam um objeto como parte da simulação física. Guarda propriedades como massa, velocidade e arrasto, e permite o controle de como esse objeto se movimenta e gira em resposta a forças. O componente também guarda métodos para a aplicação de forças sobre o objeto.

#### [Collider](http://docs.unity3d.com/Manual/CollidersOverview.html)

Componentes que marcam o volume físico de um objeto, assim como o material físico (com atrito e elasticidade) que define parte de seu comportamento. Existem vários tipos de colisores, cada um com formato diferente (por exemplo, [BoxCollider](http://docs.unity3d.com/Manual/class-BoxCollider.html), [SphereCollider](http://docs.unity3d.com/Manual/class-SphereCollider.html)). Também guarda informações sobre o tipo de interação que tem com outros objetos (colisão ou sobreposição). Esse componente tem métodos e eventos que utilizamos para criar lógica para interações físicas, como `OnCollisionEnter` e `OnCollisionExit`. Para que um script possa utilizar essas funções-evento, o objeto a que está atrelado tem que ter um `Collider`.

#### Juntas: [eixo](http://docs.unity3d.com/Manual/class-HingeJoint.html) e [mola](http://docs.unity3d.com/Manual/class-SpringJoint.html)

Estes componentes criam relações entre dois objetos físicos, ou seja, que tem `RigidBody`, ou entre um objeto físico e sua posição no mundo. São utilizados para criar efeitos realistas de eixo, pêndulo, mola, corrente. Pode-se controlar a posição em que o objeto se prende a junta, possibilitando efeito de alçapão, porta ou roda, alterando as âncoras (`anchors`). Existem componentes específicos para juntas 3D e 2D. Vale olhar os projetos de exemplo neste repositório. 

### Programando física

Para manipular o comportamento físico de objetos em scripts, é importante acessar os componentes que controlam a física. O mais recorrente é acessar o `RigidBody` ou `RigidBody2D` de um objeto, seja ele o objeto onde o script está atrelado ou outro objeto. Isso pode ser feito acessando a propriedade `rigidbody` ou `rigidbody2D` de um `Transform`. Com esse acesso, já podemos alterar propriedades como massa (`rigidbody.mass`), uso da gravidade (`useGravity`), a velocidade atual (`velocity`) e outras.

#### Aplicando forças

Para aplicar forças em um `RigidBody` utilizamos o método `AddForce`, que recebe um vetor que representa tanto a direção quanto a magnitude (ou seja a potência) da força a ser aplicada. No caso da física 2D, esse vetor é representado por um `Vector2` e na física 3D, por um `Vector3`.

```
// em 3D
rigidbody.AddForce ( vetor, ForceMode.Acceleration );
// em 2D
rigidbody2D.AddForce ( vetor );
```

Se a aplicação de forças ocorrer durante vários frames (ex. enquanto um jogador tiver um botão apertado), é importante que o método `AddForce` seja alterado na função-evento `FixedUpdate`, para que a simulação física não dependa do framerate do jogo ou variações de performance.

#### Interações 

Utilizando as funções-evento dos colisores pode-se detectar quando uma colisão começa (`OnCollisionEnter`), se mantém (`OnCollisionStay`) ou termina (`OnCollisionExit`). Além de detecção e tratamentod e colisões, pode-se trabalhar usando volumes como sensores, o que tira a solidez de um volume e permite seu acesso através de funções evento como `OnTriggerEnter`, `OnTriggerStay` e `OnTriggerExit`. Essas funções podem receber como parâmetros informações sobre o objeto que colidiu com o objeto atual ou sobre a própria colisão, permitindo controles como checar o nome de um objeto ou a força e posição de uma colisão. 

Exemplo: destruir um objeto que colidir com o objeto atual.

```
void OnCollisionEnter (Collision colisao) {
    Destroy(colisao.gameObject);
}
```

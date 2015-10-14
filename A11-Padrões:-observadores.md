Nesta aula, vamos aprender sobre o pattern *observadores*, que permite o desacoplamento de classes e a comunicação organizada de sistemas diferentes.

### O que é um observador?

Vamos imaginar um exemplo: queremos um sistema de achievements / troféu para marcar o progresso e exploração do jogador. O sistema se relaciona um pouco com quase todos os cantos do código do jogo, mas não pertence ou compõe nenhum deles. Como fazer pra se comunicar e ativar esses achievements sem ter que criar referências e ligações permanentes entre classes que não são relacionadas?

O pattern se baseia em duas partes: um **notificador**, que avisa quando um determinado evento aconteceu, e um (ou mais) **observadores** que executam código quando os eventos que observam ocorrem. O notificador permite que observadores se registrem (e desregistrem) para ser notificados de algum evento, que é disparado pelo notificador. Os observadores podem se registrar em múltiplos eventos e devem definir a lógica a ser executada.

### Implementação

A implementação desse pattern no seu projeto pode ser realizada de várias maneiras. Uma forma a ser considerada é o uso de plugins ou bibliotecas, como o [MessageKit](https://github.com/prime31/MessageKit). Com essa biblioteca você basicamente cria uma tabela entre mensagens e funções que são executadas quando a mensagem é ativada. É interessante usar isso pois já tem uma série de funcionalidades, como a criação de funções com parâmetros e a lógica de usar as mensagens como `int` constantes para facilitar o auto-completar.

Outra alternativa é implementar diretamente. Como esse pattern é realmente bastante usado, linguagens mais modernas, como é o caso do `C#`, embutiram esse pattern na própria linguagem. 

Em `C#`, um `event` é um tipo especial de `delegate`, ou seja, uma forma de "guardar" referências a funções até o momento adequado de executá-las.

> Um evento é a maneira de uma classe notificar objetos que necessitam executar uma ação de algum tipo. Um evento pode ter vários assinantes. Um assinante pode manipular vários eventos de vários editores. Eventos que não possuem assinantes nunca são disparados. Normalmente, os eventos são usados para sinalizar ações do usuário como cliques de botão ou seleções de menu em interfaces gráficas do usuário. (*MSDN*)

#### Notificador

No notificador, definimos uma `delegate` com o tipo de função que pode ser usada para tratar um evento. Depois, é criado um `event` usando essa `delegate`, ao qual outras classes podem registrar-se para serem notificadas.

```c#
public class Notificador : MonoBehaviour
{
  public delegate void Tratar ();
  public static event Tratar quandoApertarEspaco;
  
  void Update () 
  {
    if (Input.GetKeyDown(KeyCode.SPACE)) 
    {
      // só dispara se tiver observadores
      if (quandoApertarEspaco != null) 
      {
        // dispara a notificacao / evento
        quandoApertarEspaco ();
      }
    }
  }
  
}
```

#### Observador

O observador define uma função que segue a definição da `delegate`. Essa função será então registrada e conectada ao evento da classe notificadora. É **essencial** que seja definido tanto o registro quando o res-registro desse observador, caso contrário podem acontecer erros e problemas de performance (*memory leaks*).

## Saiba mais

+ Docs: [Eventos](http://msdn.microsoft.com/pt-br/library/awbftdfh.aspx)
+ Vídeo: [Events na Unity (EN)](https://unity3d.com/pt/learn/tutorials/modules/intermediate/scripting/events)
+ Vídeo: [Delegates (EN)](https://unity3d.com/pt/learn/tutorials/modules/intermediate/scripting/delegates)
+ Artigo: [Events (EN)](http://msdn.microsoft.com/en-us/library/aa645739(v=vs.71).aspx)
+ GitHub: [MessageKit](https://github.com/prime31/MessageKit)

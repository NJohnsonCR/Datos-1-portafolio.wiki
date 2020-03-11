## 6 de Marzo
**Se realizó el quiz 2**
# Patrones Creacionales 
Abstracta el proceso de instanciación, lo simplificamos. Tratamos de lograr que el sistema en general sea dependiente de como son creados y compuestos los objetos. Se enfoca de encapsular el conocimiento que el sistema usa con las clases concretas. Oculta el proceso como las instancias se crean.
## Singleton
Se asegura que se cree una sola instancia y crea un punto de acceso global. Singleton define una instancia estática. Aplica cuando solo se debe crear una sola instancia de una clase .
![](https://lh3.googleusercontent.com/proxy/qN9rNq7DtPfXBX3ogKPtW4whldRd0nOgTM_xsYmz13UT9mabsesz0ih6Jqy9OBAH4qsn0fAdcPbhL7IAKPKmfpF4zmas50UydkmIxXGoDuptDz1yoq9rDSBPxLM)

## Abstract Factory 
Se encarga de hacer una interfaz para crear familias relacionadas o objetos dependientes sin especificar su clase concreta. Se maneja una instancia única de ConcreteFactory. Permite crear productos diferentes.Aplica cuando: Yo necesito que un sistema me brinde una creación de productos, el sistema debe ser independiente de como los productos son creados, compuestos o representados. 
![](https://miro.medium.com/max/568/1*qWRYA76F_iuxL_BOsYdVtA.png)
# Patrones Estructurales
Consiste en como la clases y los objetos son creados para formar estructuras más grandes. Describe formar de componer objetos para hacer nuevas funcionalidades, usando composición de objetos.
## Facade
Proveer una interfaz unificada para crear una serie de interfaces en un subsitema. El facade define una interfaz de alto nivel que hace los subsistemas más faciles de usar. Clientes se comunican con los subsistemas mediante el facade. Se aplica cuando se quiere proveer una simple interfaz para un subsistema complejo. Se quiere dar una simple vista de los subsistemas para que los clientes sea suficiente.


![](https://www.cs.unc.edu/~stotts/GOF/hires/Pictures/facad057.gif)
## Adapter
Nos permite crear una interfaz de una clase en otra clase que el cliente está esperando. Adapter nos permite que las clases trabajen entre sí. Aplica cuando se quiera usar una clase que ya existe pero la interfaz no es compatible con la que usted necesita.
![](https://media.geeksforgeeks.org/wp-content/uploads/classDiagram33.jpg)

# Patrones de comportamiento
El patron nos describe los patrones de comunicación entre clases y objetos. Se concetran el algoritmo y asginación de responsabilidades entre objetos, define la intercomunicación entre ellos.
## Observer
Define la dependencia de uno a muchos, si algo cambia en un objeto de interés todos los listeners u obeservers se dan cuenta del cambio. Se manda una comunicación masiva de cambio de estado, o el observador recibe constantemente preguntas de si hubo algún cambio. Aplica cuando una abstracción contiene dos aspectos, uno dependiente del otro. Este patrón permite comunicaciones masivas. Cuesta que el observador se de cuenta de lo que ocurrió.
![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a8/Observer_w_update.svg/500px-Observer_w_update.svg.png)

**Tarea Moral investigar que es un patrón de arquitectura** 
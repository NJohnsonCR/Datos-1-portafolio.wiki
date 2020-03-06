Se realizó el quiz 2 
# Patrones Creacionales 
Abstracta el proceso de instanciación, lo simplificamos. Tratamos de lograr que el sistema en general sea dependiente de como son creados y compuestos los objetos. Se enfoca de encapsular el conocimiento que el sistema usa con las clases concretas. Oculta el proceso como las instancias se crean.
## Singleton
Se asegura que se cree una sola instancia y crea un punto de acceso global. Singleton define una instancia estática. Aplica cuando solo se debe crear una sola instancia de una clase .
![](https://lh3.googleusercontent.com/proxy/qN9rNq7DtPfXBX3ogKPtW4whldRd0nOgTM_xsYmz13UT9mabsesz0ih6Jqy9OBAH4qsn0fAdcPbhL7IAKPKmfpF4zmas50UydkmIxXGoDuptDz1yoq9rDSBPxLM)

## Abstract Factory 
Se encarga de hacer una interfaz para crear familias relacionadas o objetos dependientes sin especificar su clase concreta. Se maneja una instancia única de ConcreteFactory. Permite crear productos diferentes.Aplica cuando: Yo necesito que un sistema me brinde una creación de productos, el sistema debe ser independiente de como los productos son creados, compuestos o representados. 
# Patrones Estructurales
Consiste en como la clases y los objetos son creados para formar estructuras más grandes. Describe formar de componer objetos para hacer nuevas funcionalidades, usando composición de objetos.
## Facade
Proveer una interfaz unificada para crear una serie de interfaces en un subsitema. El facade define una interfaz de alto nivel que hace los subsistemas más faciles de usar. Clientes se comunican con los subsistemas mediante el facade 
![](https://www.cs.unc.edu/~stotts/GOF/hires/Pictures/facad057.gif)

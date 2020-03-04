**Quiz al principio de la clase**
# Diagramas de clase y Patrones de Diseño
Es importante planificar a la hora de realizar un proyecto muy grande para poder asegurarme el éxito.
Hay maneras formales de realizar nuestros trabajos:
1. Metodologías de planificación de proyectos 
2. Administración de proyectos.
3. Buenas practicas y herramientas.
## UML (Unified Modeling Language)
El uso de UML te da una ventaja profesional y estándar para crear artefactos durante el SDLC (Software Development Life Cycle). Piensen en UML como una notación formal para ingenieros en computadores, justo como un plano de una casa puede ser entendido por cualquier persona así también funciona un UML. 
En medio de este caos existieron métodos fundamentales de lenguaje de modelado.
1. Booch
2. OOSE
3. OMT

Los autores de estos tres métodos implementaron y colaboraron para realizar una solo lenguaje de modelado, estos autores fueron Grady Booch, Ivar Jacobson y James Rumbaugh. En 1996 se lanza la primera versión de UML, actualmente el OMG (Object Management Group) mantiene el estándar de UML. 

### ¿Por qué modelar es necesario?

Todos queremos realizar un buen software, entonces:
* Construimos modelos o diagramas para que comuniquen sus estructuras entre sí.
* Creamos modelos para visualizar y controlar la estructura del sistema de arquitectura.
* Creamos modelos para poder entender mejor el sistema que estamos creando.
* Creamos modelos para manejar y gestionar los riesgos.

Modelamos porque es bien aceptado como una estrategia de un ingeniero utilizada en varios campos.

Un modelo es en pocas palabras una simplificación de la realidad o sea una abstracción.

UML esta compuesto de tres tipos de modelos:
* Modelo Funcional
* Modelo de Objetos
* Modelos de Dinámica

Cada modelo está compuesto por una serie de diagramas 

### Diagrama de Clases
Nos provee una vista estática (porque estoy conceptualizando la posible solución). Este diagrama captura la estructura del objeto. Incluye todas las estructuras de los datos y sus operaciones en sus datos. No contiene ninguna información relacionada con comportamiento dinámico.

Esta representada por el nombre de la clase, luego sus atributos( tipo y el nombre del atributo) y por último sus operaciones.

![](https://www.utn.edu.ec/reduca/programacion/poo/diagramaClase.png)

### Notación de una clase
![](https://www.ionos.es/digitalguide/fileadmin/DigitalGuide/Screenshots_2019/klassendiagramme-uml-ES-11.png)

**Tarea Moral: ¿Cuál es la diferencia entre composición y agregación?**
#####################################**Continuacion de la clase pasada**########################################

Hay diferentes herramientas comerciales que se pueden utilizar para hacer diagramas de clases.

### Herramientas:
* Microsoft Visio
* Lucid Chart
* IBM Rationan Software Architect
* Eclipse plugins
* DIA
### Modelado Conceptual

* -Tener una imagen general de lo que se está atacando.
* -Un diagrama general ayudaría bastante

### Fase del Análisis

* En esta fase se necesita tener hacer una investigación mas profunda.
* Sentarse con el cliente para entender que es lo que él quiere.

Una historia de usuario es una historia simple de recolectar requerimientos. Por ejemplos: "Yo como usuario, quiero subir fotos para poder compartirlas con otros", "Yo como administrador quiero aprobar fotos antes de que sean subidas para ver si son apropiadas".

Otra herramienta importante para poder entender de manera mas fácil el problema, es el crear prototipos, un prototipo es una forma básica del sistema que se quiere crear.

### Etapa de Diseño:

Es el paso final del proceso OOD. Con los datos que se recopilaron anteriormente, se crea un diseño final.

-Paso 1: Poner especial atención en los sustantivos de las user stories 

* Nunca encontrar todas las clases de un solo, o pensar de un solo todo lo que se quiere hacer.
* El diseño final puede verse completamente diferente de la versión final .

-Paso 2: Identificar asociaciones 

* Identificar como las clases interaccionan entre ellas . Por ejemplo, se puede encontrar que la clase "Carro" necesita una clase "Motor".
* Encontrar asociaciones puede resultar en borrar clases o agregar nuevas.

-Paso 3: Identificar atributos y métodos.

* Agregar todos los atributos y métodos para cada clase identificada.
* Intenta pensar de un punto de vista general en ver como cada clase tiene su rol.

Al principio el proceso puede ser difícil de usar, con la práctica uno se familiariza más.

# Patrones de diseño 
## ¿Que es un patrón?
Una regularidad discernible en el mundo, es decir algo que se está repitiendo 

Los diseñadores expertos reusan soluciones que han trabajado en el pasado. La experiencia les hará saber si una solución es aplicable o no.

## Patrones de Diseño en el contexto de POO
Es una solución general reutilizable en un contexto de diseño de software. Un patrón contiene una descripción de como se comunican las clases o los objetos en un tema específico. 

Un oatrón es una buena práctica que ya han sido comprobados en el desarrollo de software. Los patrones de diseño son conocidos usualmente por los profesionales de software.
### Historia 
El primer catalogo de diseño fue recompilado por:
Erich Gamma, Richard Helm, Ralph Johnson, John Vlissides.

Ellos recompilaron las mejores prácticas en cuanto a diseño de software, propusieron patrones de diseño diseñados por ellos mismos, el libro se convirtió en un clásico y es usado aún como referencia.
###Categorias

Los patrones se dividen entre propósito y Scope.

Propósito refleja lo que el patrón va a hacer y Scope especifica si el patrón aplica a las clases y los objetos.

Propósitos se dividen en Creacionales, Estructurales y 

## kinky nasty ##








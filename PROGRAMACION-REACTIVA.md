## ¿QUE ES EL PARADIGMA DE PROGRAMACION REACTIVA?
_La programación reactiva es un paradigma de programación que se centra en la propagación automática de cambios y la gestión eficiente de eventos asincrónicos en un sistema de software. Se basa en el concepto de "reactividad", que implica la capacidad de detectar y reaccionar automáticamente a los cambios en los datos o en el estado del sistema, sin que el programador tenga que gestionar explícitamente cada detalle._

![1_ZkAprewk9lfi0T6r6dagfw](https://github.com/Carlosmicael/Reactiva_Scala/assets/116389799/94bf82b2-873a-43ee-9be4-5d55bff2cd37)

_En la programación reactiva, los componentes del sistema están diseñados para responder de manera automática a los cambios en lugar de esperar activamente la entrada del usuario o eventos externos. Esto se logra mediante el uso de flujos de datos y observables, donde los cambios en un objeto generan automáticamente actualizaciones en otros objetos que dependen de él. Este enfoque es particularmente útil en entornos donde la concurrencia y la asincronía son comunes, como en aplicaciones web interactivas, sistemas de transmisión de datos en tiempo real y aplicaciones multimedia._

![unnamed-11](https://github.com/Carlosmicael/Reactiva_Scala/assets/116389799/7358edec-591e-44b3-86ee-1e5e76369f4d)


## CASOS RELACIONADOS CON LA PROGRAMACION REACTIVA

### MANIFIESTO REACTIVO=>
_El Manifiesto Reactivo es una declaración de principios que surgió en la comunidad de desarrollo de software como una respuesta a los desafíos emergentes asociados con sistemas distribuidos y concurrentes. Este manifiesto proporciona una guía de los principios fundamentales de la programación reactiva. Aquí está el resumen de los principios del Manifiesto Reactivo:_

### 1. Responsivo=>
_El sistema debe responder de manera oportuna y en forma robusta a las solicitudes de los usuarios, proporcionando una experiencia de usuario consistente y predecible._

### 2. Resiliente=>
_El sistema debe ser capaz de recuperarse y adaptarse a las fallas y errores, de manera que continúe operando de manera eficiente y mantenga la integridad de los datos._

### 3. Elástico=>
_El sistema debe ser capaz de escalar vertical u horizontalmente para manejar diferentes niveles de carga y demanda, distribuyendo eficientemente los recursos disponibles._

### 4. Orientado a Mensajes=>
_Los componentes del sistema deben interactuar mediante mensajes asincrónicos para garantizar un acoplamiento más débil, permitiendo la escalabilidad y la flexibilidad._

## EJEMPLO EN SCALA

![scala-historia-recluit](https://github.com/Carlosmicael/Reactiva_Scala/assets/116389799/7c4294dc-38ed-4d57-870a-7a2cb4336a5e)

```scala
class MyActor extends Actor {
  def receive: Receive = {
    case "Hola" =>
      println("¡Hola desde MyActor!")
    case "Adiós" =>
      println("Adiós desde MyActor")
      context.stop(self)
  }
}
 val system = ActorSystem("EjemploSystem")
 val myActor = system.actorOf(Props[MyActor], "MiActor")
 myActor ! "Hola"
 myActor ! "Adiós"
 system.terminate()
```

## EXPLICACION DEL CODIGO:

* Responsivo=>El actor responde de manera oportuna a los mensajes que recibe.
```scala
  class MyActor extends Actor {
  def receive: Receive = {
    case "Hola" =>
      println("¡Hola desde MyActor!")
    case "Adiós" =>
      println("Adiós desde MyActor")
      context.stop(self)
  }
}
```
* Resiliente=>El actor maneja el mensaje "Adiós" y se detiene de manera ordenada.
```scala
  class MyActor extends Actor {
  def receive: Receive = {
    case "Hola" =>
      println("¡Hola desde MyActor!")
    case "Adiós" =>
      println("Adiós desde MyActor")
      context.stop(self)
  }
}
```
* Elástico=>Akka permite la creación y gestión de múltiples actores que pueden escalar para manejar una mayor carga.
```scala
  val system = ActorSystem("EjemploSystem")
  val myActor = system.actorOf(Props[MyActor], "MiActor")
  myActor ! "Hola"
  myActor ! "Adiós"
```
* Orientado a Mensajes=>La comunicación entre actores se realiza mediante mensajes asincrónicos, lo que favorece un acoplamiento más débil.
```scala
class MyActor extends Actor {
  def receive: Receive = {
    case "Hola" =>
      println("¡Hola desde MyActor!")
    case "Adiós" =>
      println("Adiós desde MyActor")
      context.stop(self)
  }
}
```
### PATRON OBSERVER=>
_Es un patrón de diseño de software para establecer una relación de dependencia uno a muchos entre objetos, de modo que cuando un objeto cambia su estado, todos sus dependientes son notificados y actualizados automáticamente el contexto de la programación reactiva, el patrón Observer es especialmente útil para gestionar eventos y propagar cambios de manera eficiente. Aquí hay una breve descripción de cómo funciona:_

### 1. Sujeto (Subject):=>
_Es el objeto que tiene la información o el estado que otros objetos (llamados observadores) quieren seguir. Cuando el sujeto cambia, notifica a sus observadores._

### 2. Observador (Observer):=>
_Es el objeto que depende del sujeto y espera ser notificado sobre cualquier cambio en el sujeto. El observador se registra con el sujeto para recibir notificaciones._

### 3. Notificación:=>
_Cuando el estado del sujeto cambia, se notifica a todos los observadores registrados, informándoles sobre el cambio. Cada observador puede entonces actualizar su propio estado o realizar cualquier acción correspondiente al cambio notificado._

## EJEMPLO EN SCALA

![1920px-Observer_w_update svg](https://github.com/Carlosmicael/Reactiva_Scala/assets/116389799/e9b16e6d-aa9e-4af4-ab97-76acb69decb9)

```scala
import scala.collection.mutable.ListBuffer
class Sujeto {
  private var observadores = ListBuffer[Observador]()

  def agregarObservador(observador: Observador): Unit = {
    observadores += observador
  }

  def eliminarObservador(observador: Observador): Unit = {
    observadores -= observador
  }

  def notificarCambios(): Unit = {
    for (observador <- observadores) {
      observador.actualizar()
    }
  }
}
trait Observador {
  def actualizar(): Unit
}
class ObservadorConcreto extends Observador {
  def actualizar(): Unit = {
    println("Se ha producido un cambio. Actualizando...")
  }
}
val sujeto = new Sujeto
val observador = new ObservadorConcreto
sujeto.agregarObservador(observador)
sujeto.notificarCambios()
```
## EXPLICACION DEL CODIGO:

* Sujeto:=>El sujeto en este código es la clase Sujeto. Tiene métodos para agregar observadores (agregarObservador), eliminar observadores (eliminarObservador), y notificar cambios a los observadores (notificarCambios).

```scala
 class Sujeto {
  private var observadores = ListBuffer[Observador]()
  def agregarObservador(observador: Observador): Unit = {
    observadores += observador
  }
  def eliminarObservador(observador: Observador): Unit = {
    observadores -= observador
  }
  def notificarCambios(): Unit = {
    for (observador <- observadores) {
      observador.actualizar()
    }
  }
}
```
* Observador:=>El observador es representado por el trait (trait) llamado Observador. Este trait define un método abstracto actualizar, que debe ser implementado por las clases concretas que actúan como observadores.

```scala
  trait Observador {
  def actualizar(): Unit
}
```
* Implementación Concreta del Observador:=>Una implementación concreta del observador es la clase ObservadorConcreto. Esta clase extiende el trait Observador e implementa el método actualizar, que en este caso, imprime un mensaje indicando que se ha producido un cambio.

```scala
  class ObservadorConcreto extends Observador {
  def actualizar(): Unit = {
    println("Se ha producido un cambio. Actualizando...")
  }
}
```
* Uso del Patrón Observer:=>En esta parte, se crea una instancia del sujeto (Sujeto) y otra del observador concreto (ObservadorConcreto). Luego, el observador se agrega a la lista de observadores del sujeto usando agregarObservador. Finalmente, se notifican cambios en el sujeto llamando a notificarCambios. En este caso, el observador concreto imprime un mensaje indicando que se ha producido un cambio.

```scala
val sujeto = new Sujeto
val observador = new ObservadorConcreto

sujeto.agregarObservador(observador)
sujeto.notificarCambios()
```

### FRAMEWORKS REACTIVOS=>
_Los frameworks reactivos son conjuntos de herramientas y bibliotecas Estos frameworks están diseñados para abordar los desafíos de la programación reactiva, como la concurrencia, la asincronía y la gestión eficiente de eventos._

### 1. Akka (Scala/Java):=>
_Akka es un toolkit y framework para construir sistemas concurrentes y distribuidos basados en el modelo de actores. Proporciona abstracciones para gestionar concurrencia, distribución y tolerancia a fallos._

### 2. Spring WebFlux (Java):=>
_Spring WebFlux es un módulo de Spring Framework que proporciona soporte para programación reactiva en aplicaciones web. Utiliza el modelo de programación reactiva basado en el estándar Reactor._

### 3. RxJS (JavaScript):=>
_RxJS es una biblioteca para programación reactiva en JavaScript. Implementa el patrón Observable y proporciona operadores para manejar flujos de datos asincrónicos._





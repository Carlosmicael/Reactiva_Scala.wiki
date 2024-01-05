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
Nuestro robot cuenta con una placa Arduino Uno R3 que necesita una fuente de alimentación externa de 9V. Gracias a esta placa que cuenta con entradas y salidas tanto digitales como analógicas, hemos podido conectar los sensores y actuadores necesarios para el funcionamiento de nuestro robot.

**Switch:** este sensor puede adoptar dos valores (digital), cuando está en 0 el robot no se mueve independientemente del resto de estados de los otros sensores, los leds permanecen apagados en este estado. Cuando lo ponemos en 1, los motores adoptan el último estado en el que estaban antes de apagarse, inicialmente cuando cargamos el programa, estos están parados. Para conectar el switch hemos necesitado una resistencia de 330Ω, esta a su vez va conectada por una parte a tierra y por la otra al pin 3 de la placa y al sensor. La otra conexión del switch va a la alimentación de 5V.  
  
**Botón:** este sensor también puede adoptar dos valores, 0 y 1. Si el switch está activo, entonces el comportamiento del robot, depende de este botón. Este sensor va conectado por un lado a una resistencia de 220Ω, la cual va por una parte al pin 2 y por otra parte a la tierra. La otra parte del botón va conectada a la alimentación de 5V.  
  
**Motor:** actuador analógico que puede adoptar valores de 0 a 255 pwm. Los motores necesitan de un transistor el cual tiene 3 pines, el emisor va conectado al motor y al led, el pin base va a una resistencia de 330Ω conectada al pin 12 o 13 y, el pin colector va conectado a la alimentación. La otra conexión que le llega al motor es la de tierra.  
  
**Led:** actuador digital que depende del estado del motor, van en el mismo thread, por lo que cuando estos estén en funcionamiento, los leds estarán encendidos y, apagados en caso contrario. Un led va conectado por una parte a tierra y, por la otra, en serie al motor. 
  
Para hacer el código de la placa arduino, hemos necesitado de threads para un funcionamiento de forma paralela, de otra forma (secuencial), los botones podrían no tener efecto en la actuación de los motores, el programa puede estar leyendo otras entradas o ejecutando otras partes del código cuando pulsamos el botón, entonces el estado no cambiaría. De esta forma, con threads, el programa está atento a las dos lecturas de los botones y a la vez puede enviar ordenes a los motores.
PONER IMAGENES TINKERCAD DE CADA ELEMENTO

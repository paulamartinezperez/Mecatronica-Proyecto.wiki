<p align="center"> 
<img src="https://github.com/paulamartinezperez/Mecatronica-Proyecto/blob/main/imagenes/3.png" width="800">
</p>  
  
  
  

Nuestro robot cuenta con una [placa Arduino Uno R3](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#1-arduino-uno) que necesita una [fuente de alimentación externa](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#1-pila-9v) de 9V. Gracias a esta placa que cuenta con entradas y salidas tanto digitales como analógicas, hemos podido conectar los sensores y actuadores necesarios para el funcionamiento de nuestro [robot](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#resultado-final).
  
[**Pulsador:**](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#1-pulsador) este sensor puede adoptar dos valores (digital), 0 y 1. El comportamiento del robot y de los leds dependen de este botón. Este sensor va conectado por un lado a una resistencia de 220Ω, la cual va por una parte al pin 11 y por otra parte a la tierra. La otra parte del botón va conectada a la alimentación de 5V.  
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Mecatronica-Proyecto/blob/main/imagenes/esquema_boton.PNG" width="500">
</p> 
  
[**Motor:**](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#1-motor-corriente-continua) actuador analógico que puede adoptar valores de 0 a 255 pwm. Los motores necesitan de un [transistor](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#2-transistor) que sirve para controlar el fluyo de corriente electrica. Este tiene 3 pines, el emisor va conectado al motor y al led, el pin base va a una resistencia de 330Ω conectada al pin 12 o 13 y, el pin colector va conectado a la alimentación. La otra conexión que le llega al motor es la de tierra.  
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Mecatronica-Proyecto/blob/main/imagenes/esquema_motor.PNG" width="500">
</p>
    
[**Led:**](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#2-leds) actuador digital, los estados de los leds dependen del pulsador, van en un thread a parte del motor. Un led va conectado por una parte a tierra y por otra a la resistencia y a su vez esta, al pin. 
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Mecatronica-Proyecto/blob/main/imagenes/esquema_led.PNG" width="500">
</p>
  
Para hacer el código de la placa [arduino](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#1-arduino-uno), hemos necesitado de threads para un funcionamiento de forma paralela, de otra forma (secuencial), el [botón](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#1-pulsador) podrían no tener efecto en la actuación de los [motores](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#1-motor-corriente-continua) o de los [leds](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#2-leds), el programa puede estar leyendo otras entradas o ejecutando otras partes del código cuando pulsamos el [botón](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#1-pulsador), entonces el estado no cambiaría. De esta forma, con threads, el programa está atento a la lectura del [botón](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#1-pulsador) y a la vez puede enviar ordenes a los [motores](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#1-motor-corriente-continua) y a los [leds](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#2-leds).  
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Mecatronica-Proyecto/blob/main/imagenes/tinkercad_programa.png" width="700">
</p>   

Para probar el circuito en tinkercad pincha [aqui](https://www.tinkercad.com/things/f5TfxDtj9QL-mecatronica/editel?sharecode=VNtypwXYsZyICn77l3RfyBeHA-8zi4g4s2Nj291muSU) 
     
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Mecatronica-Proyecto/blob/main/imagenes/TINKERCAD.gif" width="700">
</p> 

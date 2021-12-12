<p align="center"> 
<img src="https://github.com/paulamartinezperez/Mecatronica-Proyecto/blob/main/imagenes/Rosa%20Blanco%20Cosm%C3%A9ticos%20Belleza%20Pinceladas%20Portada%20de%20Facebook.png" width="800">
</p>  
  
  
  

Como ya habíamos comentado antes, nuestro robot es un **vehículo móvil terrestre**, y como tal, dispone de **efectores** para la locomoción, más concretamente **2 [ruedas](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#1-ruedas-motores) estándares de tracción y una [rueda loca](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#2-rueda-loca)**. Todas ellas están hechas de plástico, no sabemos con exactitud de qué tipo de plástico están hechas pues ya disponíamos de ellas antes de comenzar con el proyecto y no nos ha hecho falta imprimirlas. Según esto, deducimos que es un **robot estáticamente estable**, aunque no tenga alimentación, no se cae.
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Mecatronica-Proyecto/blob/main/imagenes/ruedas.jpeg" width="400">
</p>  

Nuestras 3 ruedas presentarían una **configuración** de este estilo:  
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Mecatronica-Proyecto/blob/main/imagenes/configuracion_ruedas.png" width="600">
</p>  

El **[chásis](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#3-ch%C3%A1sis)** lo hemos impreso en 3D, utilizando un filamento de material termoplástico. Dentro del [chásis](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#3-ch%C3%A1sis) se encuentran dos [motores de corriente continua](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#1-motor-corriente-continua) sujetos con 4 [tornillos roscados](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#5-tornillos-pieza-uni%C3%B3n-chasis-con-motores) (2 por cada motor) de 30mm de largo, diámetro de 3mm y con paso de [rosca](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#6-rosca-uni%C3%B3n-chasis-con-motores) de 0.5mm pueden (M3).    
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Mecatronica-Proyecto/blob/main/imagenes/motores.jpeg" width="400">
</p>  
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Mecatronica-Proyecto/blob/main/imagenes/montaje_motores.jpeg" width="400">
</p> 
  
La **[rueda loca](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#2-rueda-loca)** (2 GDL) está sujeta al chásis con 8 [tornillos roscados](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#7-tornillos-peque%C3%B1os-rueda-loca-) de 8mm de largo, diámetro 3mm y paso de rosca 0.5mm. Los [tornillos](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#7-tornillos-peque%C3%B1os-rueda-loca-) encajan de dos en dos, uno por cada lado del chásis a través de tuercas M3 (paso de rosca 0.5mm) de 8mm. 
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Mecatronica-Proyecto/blob/main/imagenes/rueda_loca.jpeg" width="400">
</p>  
  
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Mecatronica-Proyecto/blob/main/imagenes/montaje_ruedaLoca.jpeg" width="400">
</p>  
  
Las [piezas](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#4-pieza-uni%C3%B3n-ch%C3%A1sis-con-motores) que sujetan los [motores](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#1-motor-corriente-continua) al [chásis](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#3-ch%C3%A1sis) con los [tornillos](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#5-tornillos-pieza-uni%C3%B3n-chasis-con-motores) también disponíamos de ellas con anterioridad, también de los [motores](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#1-motor-corriente-continua) por lo que las [ruedas](https://github.com/paulamartinezperez/Mecatronica-Proyecto/wiki/Dise%C3%B1o-3D#1-ruedas-motores) encajan a la perfección en estos.  
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Mecatronica-Proyecto/blob/main/imagenes/motor-rueda.jpeg" width="400">
</p>

El **[pulsador](https://github.com/paulamartinezperez/Mecatronica-Proyecto/blob/main/imagenes/pulsador_muelle.png)** es nuestro único sensor, es mecánico y binario, el estado puede ser pulsado/no pulsado. El principio de funcionamiento del botón es el contacto entre dos partes conductoras. Los electrones pasan de una parte a otra cuando se aplica un campo eléctrico siempre y cuando las partes estén en conexión.   
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Mecatronica-Proyecto/blob/main/imagenes/pulsador_muelle.png" width="400">
</p>  
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Mecatronica-Proyecto/blob/main/imagenes/montaje_pulsador.jpg" width="400">
</p> 
  
**Resultado final**
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Mecatronica-Proyecto/blob/main/imagenes/robot.jpeg" width="800">
</p> 

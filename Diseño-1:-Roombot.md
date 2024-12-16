Este fue nuesta primera idea que llevamos a cabo, donde solo pudimos llegar a la fase de montaje. Para hacer este diseño, nos inspiramos en el robot educativo [Robin](https://www.fundacionayesa.org/robotica-educativa/). 

## Mecánica
Para el desarrollo de las piezas mecánicas impresas en 3D, se utilizara el software freecad.
Algunos de estos modelos funcionan como referencias para el diseños de otras piezas, por lo que no se incluyen en la impresión 3D

### Modelos de Referencia
Primero tenemos los modelos que utilizamos como referencia para poder diseñar nuestras piezas.

* [Motor](http://www.iearobotics.com/wiki/index.php?title=Freecad:_Futaba_3003):

<div align="center">
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/imagen_motor.png" alt="MOTOR" width="500"/>
</div>


* [Sensor](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD/Power_bank.FCStd):

<div align="center">
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/imagen_sensor.png" alt="SENSOR DE ULTRASONIDO" width="500"/>
</div>


* [Fuente de alimentación](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD/Power_bank.FCStd):

<div align="center">
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/imagen_power_bank.png" alt="FUENTE DE ALIMENTACION" width="500"/>
</div>

### Piezas a imprimir

A continuación tenemos las piezas que fueron diseñadas para este proyecto y que realizamos con impresión 3D

* [Base](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD/base%20servos%203003.FCStd)

<div align="center">
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/im%C3%A1gen_base.png" alt="SENSOR DE ULTRASONIDO" width="400"/>
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/DIBUJO%202D%20base%20servos%203003.png" alt="DIBUJO 2D base servos 3003" width="400"/>
</div>

* [Tapa](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD/tapa%20arduino.FCStd)

<div align="center">
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/imagen_tapa.png" alt="TAPA" width="355"/>
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/DIBUJO%202D%20tapa%20arduino.png" alt="DIBUJO 2D tapa arduino" width="400"/>
</div>

* [Rueda](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD/Rueda.FCStd)

<div align="center">
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/imagen_rueda.png" alt="RUEDA" width="400"/>
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/DIBUJO%202D%20Rueda.png" alt="DIBUJO 2D RUEDA" width="400"/>
</div>

* [Soporte del Sensor](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD/soporte-HC-SR04.FCStd)
<div align="center">
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/imagen_soporte_sensor.png" alt="SOPORTE DEL SENSOR DE ULTRASONIDO" width="370"/>
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/DIBUJO%202D%20soporte-HC-SR04.png" alt="DIBUJO 2D soporte-HC-SR04" width="450"/>
</div>

## Problemas

Durante el desarrollo de nuestro proyecto, enfrentamos una serie de problemas que afectaron tanto la fabricación como el ensamblaje del robot. A continuación, detallamos los tres principales problemas que surgieron y cómo influyeron en el proceso:


#### **1. Fragilidad de las Piezas**
Uno de los problemas más recurrentes fue que las piezas del robot se rompían con facilidad. Esto ocurrió porque algunas de las partes fueron diseñadas con paredes y estructuras demasiado delgadas, lo que las hacía vulnerables a fracturas durante el ensamblaje o el uso. Esto nos llevaría a rediseñar ciertas piezas, aumentando su grosor.

<div align="center">
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/im%C3%A1gen_problema_base_rota.jpg" alt="BASE ROTA" width="370"/>
</div>

#### **2. Componentes que No Cabían**
Otro problema significativo fue la falta de espacio interno para los componentes electrónicos y mecánicos. Durante la fase de diseño, utilizamos un servomotor generado en freecad que era más pequeño que el tamaño real, lo que resultó en que no encajaran correctamente dentro de la estructura del robot. Para solucionarlo, tendríamos que realizar ajustes en el diseño CAD, ampliando el espacio interno y reorganizando la distribución de los componentes.

<div align="center">
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/im%C3%A1gen_problema_motores_espacio.jpg" alt="MOTORES ESPACIO" width="370"/>
</div>

#### **3. Desajustes en los Agujeros de Ensamblaje**
Finalmente, enfrentamos problemas al intentar ensamblar las piezas utilizando tornillos, ya que los agujeros diseñados no encajaban con precisión entre las piezas, posiblemente por un fallo de la impresión en 3D. Esto dificultó el montaje y requeriría realizar modificaciones manuales, como perforar nuevamente algunos agujeros o ajustar las medidas de las piezas.

<div align="center">
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/im%C3%A1gen_problema_agujeros.jpg" alt="AGUJEROS" width="370"/>
</div>
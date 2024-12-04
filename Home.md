# Robot Educativo Roombot

![](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/ensamble.png)

## Ideas

Partimos buscando robots educativos en la web cuando nos topamos con el robot [Robin](https://www.fundacionayesa.org/robotica-educativa/), que destacó por su enfoque en la enseñanza y su diseño accesible para principiantes. A partir de esta inspiración, nos propusimos desarrollar un robot similar. A partir de esta idea principal, comenzamos con una lluvia de ideas para la construcción de secciones del robot.

lo primero que había que hacer era unir los servos para tener estabilidad por lo que se optó por la idea de utilizar dos piezas con tornillos para unir los servo motores.

![](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/union_servos_v1.png)

## Materiales

|Material|Descrpición|Cantidad|Precio Unitario|Total|
|--------|--------|--------|--------|--------|
|[Servos S3003](https://tienda.bricogeek.com/motores/118-servomotor-de-rotacion-continua-s3003-360-grados.html?_gl=1*wpo0ib*_up*MQ..*_gs*MQ..&gclid=CjwKCAiAmMC6BhA6EiwAdN5iLUenqyrLDqoyLPSXYJe74JaP-sxBFcWkOzfVCw8dTVSFwmqRdz2SRBoC3bQQAvD_BwE)||2|5.75 EUR|11.5 EUR|
|Rueda Loca||1|3.30 EUR|3.30 EUR|
|Ardiono UNO R3||1|||
|Protoboard||1|||
|sensor Ultrsónico||1|3.04 EUR|3.04 EUR|
|Switch On/Off||1|||
|LED||1|||
|Resistencias Xohms||4|||
|Junta Tórica||2|||

## Mecánica
Para el desarrollo de las piezas mecánicas impresas en 3D, se utilizara el software freecad.
Algunos de estos modelos funcionan como referencias para el diseños de otras piezas, por lo que no se incluyen en la impresión 3D

### Modelos de Referencia
Primero tenemos los modelos que utilizamos como referencia para poder diseñar nuestras piezas.

* [Motor](http://www.iearobotics.com/wiki/index.php?title=Freecad:_Futaba_3003):

![](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/imagen_motor.png)

* [Sensor](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD/Power_bank.FCStd):

![](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/imagen_sensor.png)

* [Fuente de alimentación](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD/Power_bank.FCStd):

![](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/imagen_power_bank.png)

### Piezas a imprimir

A continuación tenemos las piezas que fueron diseñadas para este proyecto y que realizamos con impresión 3D

*[Base](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD/base%20servos%203003.FCStd)

![](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/im%C3%A1gen_base.png)

*[Tapa]https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD/tapa%20arduino.FCStd

![](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/imagen_tapa.png)

*[Rueda](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD/Rueda.FCStd)

![](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/imagen_rueda.png)

*[Soporte del Sensor](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD/soporte-HC-SR04.FCStd)

![](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/imagen_soporte_sensor.png)


## Electrónica

## Electrónica

En esta sección se presentan los elementos relacionados con el diseño electrónico del proyecto. Incluye tanto el bosquejo realizado en TinkerCAD como el esquema electrónico detallado, los cuales proporcionan una visión clara de la configuración y las conexiones utilizadas.

* **Bosquejo en TinkerCAD**  
  El bosquejo desarrollado en TinkerCAD ilustra la disposición física de los componentes electrónicos. Este diseño inicial permite visualizar cómo se integran las distintas partes en el proyecto.  

  ![](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Design/Plate_design.png)

* **Esquema Electrónico**  
  El esquema electrónico muestra el circuito en detalle, destacando las conexiones y los componentes esenciales. Puedes acceder al esquema en formato PDF en el siguiente enlace:  
  [Esquema Electrónico](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Design/Schematic_view.pdf)

  Además, a continuación, se incluye una imagen del esquema:  

  ![](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/Schematic_view_page-0001.jpg)

## Programación

## Problemas

## Diseño Final


# Robot Educativo Roombot

![](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/ensamble.png)

## Ideas

Partimos buscando robots educativos en la web cuando nos topamos con el robot [Robin](https://www.fundacionayesa.org/robotica-educativa/), que destacó por su enfoque en la enseñanza y su diseño accesible para principiantes. A partir de esta inspiración, nos propusimos desarrollar un robot similar. A partir de esta idea principal, comenzamos con una lluvia de ideas para la construcción de secciones del robot.

lo primero que había que hacer era unir los servos para tener estabilidad por lo que se optó por la idea de utilizar dos piezas con tornillos para unir los servo motores.

![](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/union_servos_v1.png)

## Materiales

| **Material**            | **Descripción**                                                                                                                                                                                                                                         | **Cantidad** | **Precio Unitario** | **Total**  |
|--------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------|----------------------|------------|
|[**Servos S3003**](https://tienda.bricogeek.com/motores/118-servomotor-de-rotacion-continua-s3003-360-grados.html?_gl=1*wpo0ib*_up*MQ..*_gs*MQ..&gclid=CjwKCAiAmMC6BhA6EiwAdN5iLUenqyrLDqoyLPSXYJe74JaP-sxBFcWkOzfVCw8dTVSFwmqRdz2SRBoC3bQQAvD_BwE)|Servomotores de rotación continua con capacidad para girar 360 grados. Se utilizan para controlar el movimiento de las ruedas del robot y proporcionar un desplazamiento preciso y suave.|2| 5.75 EUR| 11.5 EUR|
|[**Rueda Loca**](https://tienda.bricogeek.com/robotica/108-rueda-loca-metalica-3-8.html?_gl=1*1vmvmbv*_up*MQ..*_gs*MQ..&gclid=CjwKCAiAmMC6BhA6EiwAdN5iLa9-VhNqSa_iuEA12n3HFz-Sq3AWOQDTkGkP9kCgAQC01IxFi0Lk9hoCkc0QAvD_BwE)|Componente utilizado como punto de apoyo adicional para equilibrar el robot. Permite una movilidad estable y sin fricción excesiva en combinación con las ruedas principales impulsadas por los servos.|1| 3.30 EUR| 3.30 EUR|
|[**Arduino UNO R3**](https://www.amazon.es/Arduino-UNO-A000066-microcontrolador-ATmega328/dp/B008GRTSV6/ref=asc_df_B008GRTSV6?mcid=b420c1d9786034879c0e6c037f557510&tag=googshopes-21&linkCode=df0&hvadid=699763564555&hvpos=&hvnetw=g&hvrand=9698159425134795350&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=1005493&hvtargid=pla-457497319401&psc=1&gad_source=1)|Microcontrolador que actúa como el cerebro del robot, gestionando las señales enviadas por los sensores y controlando los actuadores como los servos y LEDs.|1|29.00 EUR|29.00 EUR|
|[**Protoboard**](https://eu.robotshop.com/es/products/protoboard-panel-de-tamano-medio?srsltid=AfmBOoodxBSVYlM37b0Q0b8yTGHt5LKOvWJBnAJC6Pm_CWIvQqmts7ZbIqk&gQT=1)|Plataforma para montar y conectar los circuitos electrónicos de forma temporal y sin necesidad de soldadura. Permite realizar pruebas y modificaciones rápidas durante el desarrollo.                                                                  |1| 5.13 EUR|5.13 EUR|
|[**Sensor Ultrasonico**](https://tienda.bricogeek.com/sensores-distancia/741-sensor-de-distancia-por-ultrasonidos-hc-sr04.html?_gl=1*1fltegw*_up*MQ..*_gs*MQ..&gclid=CjwKCAiAmMC6BhA6EiwAdN5iLa9-VhNqSa_iuEA12n3HFz-Sq3AWOQDTkGkP9kCgAQC01IxFi0Lk9hoCkc0QAvD_BwE)|Sensor HC-SR04 utilizado para medir distancias. Emite ondas ultrasónicas y detecta los reflejos para calcular la distancia a un objeto, lo que permite al robot evitar obstáculos.|1|1.80 EUR|1.80 EUR|
|[**Switch On/Off**](https://tienda.bricogeek.com/interruptores/402-interruptor-2a.html?_gl=1*ujzbh4*_up*MQ..*_gs*MQ..&gclid=CjwKCAiAmMC6BhA6EiwAdN5iLa9-VhNqSa_iuEA12n3HFz-Sq3AWOQDTkGkP9kCgAQC01IxFi0Lk9hoCkc0QAvD_BwE)|Interruptor mecánico utilizado para encender y apagar el sistema de manera segura y práctica.|1|0.35 EUR|0.35 EUR|
|**LED**| Diodo emisor de luz utilizado como indicador visual en el proyecto, señalando el estado del sistema o proporcionando retroalimentación durante su funcionamiento.|1|N/A|N/A|
|**Resistencias Xohms**| Componentes electrónicos que limitan la corriente eléctrica, protegiendo otros elementos del circuito. Se utilizan para ajustar el voltaje y la corriente en el sistema.                                         | 4            | N/A                  | N/A        |
|[**Junta Tórica**](https://tienda.bricogeek.com/varios/1473-kit-de-juntas-toricas-225-unidades.html?_gl=1*12prck9*_up*MQ..*_gs*MQ..&gclid=CjwKCAiAmMC6BhA6EiwAdN5iLa9-VhNqSa_iuEA12n3HFz-Sq3AWOQDTkGkP9kCgAQC01IxFi0Lk9hoCkc0QAvD_BwE)|Aros de goma utilizados en los servos o piezas mecánicas como elemento de sujeción o para proporcionar un ajuste más firme y estable.|2|N/A|6.50 EUR|
|[Cables puente](https://tienda.bricogeek.com/cables/831-kit-140-cables-puente-para-prototipado.html?_gl=1*pn3l6p*_up*MQ..*_gs*MQ..&gclid=CjwKCAiAmMC6BhA6EiwAdN5iLa9-VhNqSa_iuEA12n3HFz-Sq3AWOQDTkGkP9kCgAQC01IxFi0Lk9hoCkc0QAvD_BwE)|Conductores eléctricos con conectores en ambos extremos, diseñados para realizar conexiones temporales en protoboards o entre componentes electrónicos. Existen tipo macho-macho, macho-hembra y hembra-hembra, según la necesidad del circuito.|Varios|N/A|2.45 EUR|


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

* [Base](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD/base%20servos%203003.FCStd)

![](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/im%C3%A1gen_base.png)

![DIBUJO 2D base servos 3003](https://github.com/user-attachments/assets/7589dfb7-e141-4c71-810b-2b48779528f8)

* [Tapa](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD/tapa%20arduino.FCStd)

![](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/imagen_tapa.png)

![DIBUJO 2D tapa arduino](https://github.com/user-attachments/assets/4b241a96-5186-4ec3-a426-f9f60d9bd656)

* [Rueda](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD/Rueda.FCStd)

![](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/imagen_rueda.png)

![DIBUJO 2D Rueda](https://github.com/user-attachments/assets/492703af-436f-456f-83ad-865687ea5cc5)

* [Soporte del Sensor](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD/soporte-HC-SR04.FCStd)

![](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/imagen_soporte_sensor.png)

![DIBUJO 2D soporte-HC-SR04](https://github.com/user-attachments/assets/5ec2b740-3ef4-4f59-8b90-f6d1d296d582)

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

![MODELO DEL ROBOT 2](https://github.com/user-attachments/assets/0e75724a-76b4-47cd-a807-6f6c89d32507)


# Robot Educativo Roombot

<div align="center">
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/ensamble.png" alt="ROBOT PRINCIPAL" width="700"/>
</div>

## Ideas

Partimos buscando robots educativos en la web cuando nos topamos con el robot [Robin](https://www.fundacionayesa.org/robotica-educativa/), que destacó por su enfoque en la enseñanza y su diseño accesible para principiantes. A partir de esta inspiración, nos propusimos desarrollar un robot similar. A partir de esta idea principal, comenzamos con una lluvia de ideas para la construcción de secciones del robot.

lo primero que había que hacer era unir los servos para tener estabilidad por lo que se optó por la idea de utilizar dos piezas con tornillos para unir los servo motores.

<div align="center">
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/union_servos_v1.png" alt="CROQUIS" width="500"/>
</div>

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
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/im%C3%A1gen_base.png" alt="SENSOR DE ULTRASONIDO" width="600"/>
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/DIBUJO%202D%20base%20servos%203003.png" alt="DIBUJO 2D base servos 3003" width="600"/>
</div>

* [Tapa](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD/tapa%20arduino.FCStd)

<div align="center">
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/imagen_tapa.png" alt="TAPA" width="555"/>
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/DIBUJO%202D%20tapa%20arduino.png" alt="DIBUJO 2D tapa arduino" width="600"/>
</div>

* [Rueda](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD/Rueda.FCStd)

<div align="center">
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/imagen_rueda.png" alt="RUEDA" width="600"/>
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/DIBUJO%202D%20Rueda.png" alt="DIBUJO 2D RUEDA" width="600"/>
</div>

* [Soporte del Sensor](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD/soporte-HC-SR04.FCStd)

<div align="center">
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/imagen_soporte_sensor.png" alt="SOPORTE DEL SENSOR DE ULTRASONIDO" width="520"/>
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Im%C3%A1genes/DIBUJO%202D%20soporte-HC-SR04.png" alt="DIBUJO 2D soporte-HC-SR04" width="600"/>
</div>

## Electrónica

En esta sección se presentan los elementos relacionados con el diseño electrónico del proyecto. Incluye tanto el bosquejo realizado en TinkerCAD como el esquema electrónico detallado, los cuales proporcionan una visión clara de la configuración y las conexiones utilizadas.

* **Bosquejo en TinkerCAD**  
  El bosquejo desarrollado en TinkerCAD ilustra la disposición física de los componentes electrónicos. Este diseño inicial permite visualizar cómo se integran las distintas partes en el proyecto.  

<div align="center">
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Design/modelo.png" alt="Bosquejo en TinkerCAD" width="800"/>
</div>

* **Esquema Electrónico**  
  El esquema electrónico muestra el circuito en detalle, destacando las conexiones y los componentes esenciales.

<div align="center">
  <img src="https://github.com/ori1710/Mecatronica-proyecto/blob/main/Design/plate_design.png" alt="Esquema Electrónico" width="800"/>
</div>

## Programación

Este es el código del proyecto de Mecatrónica. Haz clic en el siguiente enlace para ver el archivo principal del código:

[Click aquí para ver el código](https://github.com/ori1710/Mecatronica-proyecto/blob/main/mecatronica_proyecto/mecatronica_proyecto.ino)

### **1. Librerías y Definición de Pines**
- **Librería Servo**: Permite controlar los servomotores que dirigen las ruedas del vehículo.
- **Pines**:
  - `Trigger` y `Echo`: Usados para el sensor ultrasónico, que mide distancias.
  - `Motor_izq` y `Motor_drc`: Pines PWM conectados a los servos que controlan las ruedas izquierda y derecha.
  - `potPin`: Pin analógico conectado a un potenciómetro que ajusta la velocidad de los motores.

### **2. Variables**
- `valor`: Almacena la lectura del potenciómetro.
- `stopThreshold`: Define la distancia mínima a un obstáculo para que el vehículo se detenga y evite la colisión.

### **3. Configuración Inicial (`setup`)**
- Configura la comunicación serial para depuración.
- Define los pines del sensor ultrasónico como entrada y salida.
- Asocia los servos a los pines correspondientes.

### **4. Bucle Principal (`loop`)**
- **Medición de Distancia**: La función `getUltrasonicDistance` obtiene la distancia al obstáculo más cercano utilizando el sensor ultrasónico.
- **Control de Velocidad**:
  - La velocidad de los servos se ajusta según la lectura del potenciómetro, que mapea valores de 0 a 1000 en rangos de ángulos para los motores.
  - Los motores giran hacia adelante a distintas velocidades dependiendo del valor del potenciómetro.
- **Evitar Obstáculos**:
  - Si un obstáculo se encuentra dentro del rango definido por `stopThreshold`, la función `stopAndAvoidObstacle` detiene los motores, retrocede, gira, y luego reanuda la marcha.

### **5. Función `getUltrasonicDistance`**
- Emite un pulso de 10 µs por el pin `Trigger` y mide el tiempo que tarda en regresar el eco al pin `Echo`.
- Convierte el tiempo medido en distancia en centímetros.
- Devuelve la distancia o -1 si no se detectó ningún objeto.

### **6. Función `stopAndAvoidObstacle`**
- Detiene los motores al neutralizar los servos.
- Retrocede el vehículo invirtiendo los ángulos de los motores.
- Gira el vehículo ajustando los motores en direcciones opuestas.
- Detiene los motores nuevamente antes de continuar.

## Problemas

## Diseño Final

Mecánica:
* [Cabeza](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD%20minecraft/Cabeza.FCStd)
* [Cuerpo](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD%20minecraft/Cuerpo.FCStd)
* [Patas Delanteras](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD%20minecraft/PatasDelanteras.FCStd)
* [Patas Traseras](https://github.com/ori1710/Mecatronica-proyecto/blob/main/Ficheros%20FCSTD%20minecraft/PatasTraseras.FCStd)

<div align="center">
  <img src="https://github.com/user-attachments/assets/0e75724a-76b4-47cd-a807-6f6c89d32507" alt="MODELO DEL ROBOT 2" width="700"/>
</div>

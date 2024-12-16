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
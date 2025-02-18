restricciones de diseño identificadas (técnicas, económicas, regulatorias, de espacio, escalabilidad, temporales, etc.), arquitectura propuesta (i.e. diagrama de bloques (hardware y software)), desarrollo teórico modular: criterios de diseño establecidos, diagrama(s) de UML de la solución y de cada módulo software desarrollado, esquemático de hardware diseñados, estándares de diseño de ingeniería aplicadas. 

# Solución Propuesta

Nuestra solución consiste en el desarrollo de un sistema IoT basado en un microcontrolador que monitorea en tiempo real las condiciones ambientales de los cerros orientales de Bogotá para detectar incendios de manera temprana. Utilizamos sensores de temperatura, gas, humedad y detección de llama para recolectar datos y procesarlos en un algoritmo de decisión. Si se detecta un aumento significativo de temperatura, presencia de humo o gases peligrosos, el sistema activa alarmas visuales y sonoras en el lugar del incidente, notificando a las autoridades locales sin depender de redes de comunicación externas. Este enfoque permite una respuesta rápida y eficiente para minimizar los daños ambientales y proteger a las comunidades cercanas.

## Restricciones de Diseño:

Se optó por el uso exclusivo de Arduino, evitando otros microcontroladores y manteniendo una comunicación in situ, sin conexión a internet. La notificación de alarmas o alertas se realiza mediante un buzzer o una pantalla LCD. En cuanto a las restricciones económicas, utilizamos únicamente los elementos proporcionados en clase, incluyendo cables, sensores (humedad, gas, flama y temperatura) y actuadores (buzzer y LCD), evitando así la compra de nuevos componentes. Además, ya contábamos con un Arduino, lo que facilitó su implementación. Durante el desarrollo, enfrentamos dificultades relacionadas con el entorno de pruebas en el laboratorio, así como con el tiempo disponible tanto dentro como fuera del aula para completar el proyecto.

## Diagrama de Bloques


![Diagrama de bloquesFInal](https://github.com/user-attachments/assets/38e3686c-e992-4afa-a9d2-98a6259ee56c)



![DiagramaDeBloques2Final](https://github.com/user-attachments/assets/a324e945-744e-4266-9cbd-087c38facd92)

### Percepción:

Este bloque se encarga de medir las variables ambientales que pueden indicar un incendio. Donde utilizamos sensores como:
* **DTH11:** Mide la humedad del ambiente.
* **MQ-2:** Detecta la presencia de gases inflamables.
* **KY026:** Identifica la presencia de una llama.
* **DS18B20:** Registra la temperatura ambiental.
Los sensores capturan los valores físicos y los envían al ADC (Conversor Analógico-Digital) para que el microcontrolador pueda procesarlos.

### Computación (Microcontrolador):
El Arduino Uno R3 es el encargado de recibir los datos digitalizados, procesarlos y tomar decisiones en función de los valores detectados, luego se evalúan los datos de los sensores para determinar si hay riesgo de incendio.

### Actuación:
Si se detecta una condición de advertencia o peligro, el microcontrolador activa los actuadores correspondientes. Los actuadores utilizados fueron:

* **LCD:** Muestra información en tiempo real sobre la temperatura, humedad y nivel de gas.
* **LED RGB:** Indica el estado del sistema (verde: normal, naranja: advertencia, rojo: incendio).
* **Buzzer:** Emite una alarma sonora en caso de incendio.

## Criterios de diseño establecidos:
* **Fiabilidad y Precision:** Uso de sensores calibrados para garantizar lecturas precisas de temperatura, humedad, gases y llamas, detectando incendios con la ayuda de combinar diferentes parámetros (temperatura, gas y llama).
* **Tiempo Real y Respuesta Rapida:** Procesamiento eficiente de datos con el Arduino Uno R3, además de tener una actualización constante de mediciones con tiempos de muestreo adecuados para minimizar retardos.
* **Notificaciones In Situ:** Implementación de alarmas visuales (LED RGB) y sonoras (buzzer), visualización en tiempo real de variables en una pantalla LCD, sin depende de redes de comunicación.


![Imagen de WhatsApp 2025-02-17 a las 19 34 22_dd7b9a0f](https://github.com/user-attachments/assets/3aee1162-a304-4a88-ad4d-a174540eea54)

El sistema funciona midiendo constantemente las variables ambientales mediante sensores, procesando la información en el microcontrolador y activando alarmas visuales y sonoras en caso de detectar un incendio.
## Estándares de diseño de ingeniería aplicados:
### Estándares de Sensores y Electrónica:
* **IEEE 1451:** Interfaces de sensores inteligentes para interoperabilidad y precisión
### **Estándares de Comunicación y Datos:** 
* **I2C:** Protocolos de comunicación entre sensores y microcontrolador [3, 8]


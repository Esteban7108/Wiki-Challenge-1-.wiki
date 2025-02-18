# Configuración Experimental

## Primero se realizó un pequeño modelo en TinkerCAD para tener referencia del trabajo [4] 

![image](https://github.com/user-attachments/assets/dd8a2199-6d67-4325-b9a5-7a7d26c7778a)


Para validar el funcionamiento del prototipo, se realizaron pruebas en un ambiente controlado dentro de un salón de clases. La temperatura inicial del entorno fue de 21.12°C y la lectura inicial del sensor de gas MQ-2 fue de 410.
![image](https://github.com/user-attachments/assets/0ef641d2-f4dd-4329-b8ae-eef3c2a0d681)


Dado que las pruebas no se podían realizar en las condiciones reales de los cerros orientales de Bogotá (8°C - 13°C), se implementó una lógica que permite detectar incrementos abruptos de temperatura en relación con la temperatura base medida en tiempo real. De esta forma, el sistema se adapta automáticamente a su entorno inicial y detecta anomalías en cualquier condición de temperatura.

Además, se implementó una detección dinámica del gas en la que el sistema establece sus propios umbrales en función de la lectura inicial del sensor.

* **Advertencia de gas:** Se activa cuando la concentración de gas aumenta en un 20% sobre el valor base.
![Peligro](https://github.com/user-attachments/assets/4351d965-dac6-42f0-b839-79bc63cdebc5)


* **Alarma de fuego:** Se activa cuando la concentración de gas aumenta en un 30% sobre el valor base.

![image](https://github.com/user-attachments/assets/90bb5cbc-ba33-4570-ac63-ed573e8adbae)






El sistema se probó en tres condiciones diferentes para verificar su capacidad de detección y activación de alertas:

**Estado normal**: Sin presencia de incendios, humo o gases en niveles peligrosos.

**Prueba de detección de gas**: Simulación de una fuga de gas para evaluar la respuesta del sistema.

**Prueba de detección de llama y temperatura**: Uso de una fuente de calor para comprobar la activación de las alertas.

## Configuración de Pines del Sistema:

![image](https://github.com/user-attachments/assets/71d73f61-4810-4983-81d7-5da0bc952e0d)

## Resultados de las Pruebas
Las pruebas realizadas fueron exitosas y confirmaron que el sistema responde correctamente a los distintos escenarios. Los resultados detallados son los siguientes:

![image](https://github.com/user-attachments/assets/f3a4a3ac-6262-40b0-bf59-7361b786484b)

## Análisis de los Resultados

* **Precisión de los sensores:** El sistema logró detectar correctamente los cambios en temperatura, gas y presencia de llama. No se observaron falsas alarmas.

* **Tiempo de respuesta:** La detección fue rápida en cada prueba, sin retrasos perceptibles.

* **Dinamismo en la detección de gas:** Los umbrales de advertencia y alarma se ajustaron automáticamente en función del entorno inicial, mejorando la adaptabilidad.

* **Zonas de advertencia y alarma:** La transición de LED verde a naranja y luego a rojo se activó en los valores programados.

* **Funcionamiento del buzzer:** Se activó solo en estado de alarma, evitando alertas innecesarias en la fase de advertencia.

* **Adaptabilidad del sistema:** Gracias a la calibración de temperatura relativa, el sistema puede detectar aumentos anormales en distintos entornos sin necesidad de ajustes manuales.

# Configuración Experimental
Para validar el funcionamiento del prototipo, se realizaron pruebas en un ambiente controlado dentro de un salón de clases. La temperatura inicial del entorno fue de 21.12°C y la lectura inicial del sensor de gas MQ-2 fue de 410.

Dado que las pruebas no se podían realizar en las condiciones reales de los cerros orientales de Bogotá (8°C - 13°C), se implementó una lógica que permite detectar incrementos abruptos de temperatura en relación con la temperatura base medida en tiempo real. De esta forma, el sistema se adapta automáticamente a su entorno inicial y detecta anomalías en cualquier condición de temperatura.

El sistema se probó en tres condiciones diferentes para verificar su capacidad de detección y activación de alertas:

**Estado normal**: Sin presencia de incendios, humo o gases en niveles peligrosos.

**Prueba de detección de gas**: Simulación de una fuga de gas para evaluar la respuesta del sistema.

**Prueba de detección de llama y temperatura**: Uso de una fuente de calor para comprobar la activación de las alertas.

## Configuración de Pines del Sistema:

![image](https://github.com/user-attachments/assets/c1a19d72-3196-42fc-ae6e-3d8e5d1ce7fa)

## Resultados de las Pruebas
Las pruebas realizadas fueron exitosas y confirmaron que el sistema responde correctamente a los distintos escenarios. Los resultados detallados son los siguientes:

![image](https://github.com/user-attachments/assets/6d70b55e-718d-427a-b481-56252d6aeb2b)


## Análisis de los Resultados

* **Precisión de los sensores:** El sistema logró detectar correctamente los cambios en temperatura, gas y presencia de llama. No se observaron falsas alarmas.

* **Tiempo de respuesta:** La detección fue rápida en cada prueba, sin retrasos perceptibles.

* **Zonas de advertencia y alarma:** La transición de LED verde a naranja y luego a rojo se activó en los valores programados.

* **Funcionamiento del buzzer:** Se activó solo en estado de alarma, evitando alertas innecesarias en la fase de advertencia.

* **Adaptabilidad del sistema:** Gracias a la calibración de temperatura relativa, el sistema puede detectar aumentos anormales en distintos entornos sin necesidad de ajustes manuales.

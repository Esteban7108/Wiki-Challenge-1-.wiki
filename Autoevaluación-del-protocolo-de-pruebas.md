Se probaron los sensores de temperatura, gas, llama y humedad, así como la funcionalidad de los componentes de salida (LEDs y buzzer) y la visualización de la información en el LCD. También se validó la capacidad del sistema para notificar en tiempo real en caso de detectar un incendio.

## Prueba de Sensores de Temperatura (DS18B20)
* Se verificó la correcta lectura de la temperatura ambiente y la respuesta ante un incremento
* Se validó que el sistema activara la alerta en el LCD y en el buzzer cuando se alcanzaba el umbral de temperatura
## Prueba de Sensor de Gas (MQ-2)
* Se probó el sensor de gas MQ-2, monitoreando su valor en condiciones normales y luego simulando una mayor concentración de gases (por ejemplo, simulando una fuga de gas) para ver si el sistema detecta una advertencia o alarma de gas.
* Se comprobó que el sistema ajustara los umbrales dinámicamente según el valor base de gas obtenido al inicio.
## Prueba de Sensor de Llama
* Se verificó que el sensor de llama detectara la presencia de una llama (simulada mediante una fuente de luz cercana) y activara la alerta correspondiente en el LCD y el buzzer.
* Se validó que el sistema diferenciara la presencia de llama con la ausencia de ella y ajustara la salida en consecuencia.
## Prueba de Buzzer y LEDs
* Se validó que el buzzer sonara únicamente cuando se detectaba una condición de emergencia (fuego, gas, o llama) y se apagara en situaciones normales o de advertencia.
* Se verificó que los LEDs (rojo, verde, azul) indicaran correctamente los diferentes estados del sistema (fuego, advertencia, normal).
## Prueba de Visualización en LCD
* Se comprobó que el LCD mostrara la información de temperatura, gas, humedad y la alerta correspondiente en tiempo real.
* Se validó la correcta actualización del LCD y su capacidad para mostrar los mensajes de alerta y advertencia claramente.

### Resultados y Conclusiones

-Los sensores de temperatura, gas y llama funcionaron correctamente en su mayoría. El sensor de temperatura mostró una respuesta precisa ante variaciones de temperatura. El sensor de gas mostró lecturas realistas, y el sensor de llama activó la alerta cuando se expuso a una fuente de luz fuerte.

Los LEDs y el buzzer respondieron correctamente según las condiciones de los sensores. El sistema fue capaz de encender el LED rojo y activar el buzzer cuando se detectó un incendio, y mostró advertencias adecuadas con el LED amarillo y sin sonido cuando se detectó una concentración moderada de gas.

La visualización en el LCD fue clara y actualizada rápidamente, proporcionando información precisa sobre las condiciones en tiempo real.

**El sistema es capaz de detectar eficazmente condiciones que podrían indicar un incendio en los cerros orientales de Bogotá, como un aumento rápido de la temperatura, la presencia de gas y la detección de llama.**

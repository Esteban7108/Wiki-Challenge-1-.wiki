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

## TinkerCAD

https://www.tinkercad.com/things/8ZH3NqDQ4M8-bodacious-migelo

## Código fuente

El código fuente desarrollado para la aplicación se encuentra disponible como fichero de extensión .INO en el presente repositorio. A continuación se presenta una explicación de la lógica de funcionamiento del programa.

### Explicación

 ### **setup() – Configuración inicial del sistema**

Esta función se ejecuta una sola vez cuando el sistema enciende. Su propósito es inicializar todos los componentes, sensores y calcular valores de referencia.

* Configura los pines de los sensores, LEDs y el buzzer como entradas o salidas.

* Inicializa la comunicación serie (Serial.begin(9600)) para imprimir información de depuración en el monitor serie.

* Inicializa el sensor de temperatura (sensors.begin()) para permitir lecturas posteriores.

* Enciende la pantalla LCD (lcd.init(), lcd.backlight()) para mostrar información en tiempo real.

* Establece la temperatura base (tempBase) leyendo la primera medición del sensor DS18B20.

* Establece el valor base del sensor de gas (gas_base) y calcula los umbrales dinámicos de detección:

* GAS_WARNING → 20% más que el valor inicial.

* GAS_THRESHOLD → 30% más que el valor inicial.

### loop() – Ciclo principal del sistema

Esta función se ejecuta continuamente y realiza la detección de incendios, mostrando los resultados en la pantalla LCD y en el monitor serie.

Lo que hace esta función:

* Lee los valores actuales de los sensores:
* Temperatura desde el sensor DS18B20.
* Concentración de gas desde el MQ-2.
* Detección de llama desde el sensor de llama.
* Humedad desde el sensor correspondiente.
* Llama a la función checkFire() para evaluar si hay fuego o una advertencia de gas.
* Imprime la información en el monitor serie para depuración.
* Actualiza la pantalla LCD con la temperatura, concentración de gas y estado del sistema (normal, advertencia o alarma).
* Mantiene un pequeño retraso (delay(500)) para evitar lecturas excesivamente rápidas.

### checkFire() – Verifica si hay incendio o advertencia

Esta función evalúa si el sistema debe activar una advertencia o alarma de incendio basándose en los sensores.

* Verifica el aumento de temperatura respecto a la temperatura base.
* Verifica si el gas ha superado los umbrales de advertencia o alarma.
* Verifica si el sensor de llama detecta fuego directo.
* Activa los LEDs y el buzzer según la detección:
* LED rojo y buzzer activados si hay fuego.
* LED azul para advertencia de gas.
* LED verde si el ambiente es seguro.
* Devuelve true si se detectó un incendio, false en caso contrario.

## Actas de reunión

![image](https://github.com/user-attachments/assets/29e30c5b-d2aa-4f5e-bf7d-0270db1103b5)


![image](https://github.com/user-attachments/assets/5848e38b-a728-403b-ab1f-0ee37ae96daf)


![image](https://github.com/user-attachments/assets/b0e3d237-d720-4252-bc99-e84211be0007)

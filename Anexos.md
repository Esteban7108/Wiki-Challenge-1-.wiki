Código fuente completamente documentado, esquemáticos y material que complemente o extienda el contenido de la wiki.


`#include <Wire.h>`
`#include <LiquidCrystal_I2C.h>`
`#include <OneWire.h>`
`#include <DallasTemperature.h>`

`// Dirección del LCD I2C`
`#define LCD_ADDRESS 0x27`

`// Definición de pines del sistema`
`#define ONE_WIRE_BUS A0   // Sensor de temperatura DS18B20`
`#define BUZZER_PIN 7      // Buzzer para alarma sonora`
`#define TEMP_INCREMENTO_UMBRAL 5.0  // Incremento de temperatura en °C para alerta`
`#define TEMP_UMBRAL 27  // Umbral de temperatura fija (no se usa en este código)`
`#define GAS_SENSOR_PIN A3  // Sensor de gas MQ-2`
`#define HUMIDITY_SENSOR_PIN A1  // Sensor de humedad`
`#define FLAME_SENSOR_PIN A2     // Sensor de llama`
`#define FLAME_DETECTED 500      // Valor de detección de llama`

`// Inicialización de la pantalla LCD`
`LiquidCrystal_I2C lcd(LCD_ADDRESS, 16, 2);`
`OneWire oneWire(ONE_WIRE_BUS);`
`DallasTemperature sensors(&oneWire);`

`// Variables de temperatura`
`float tempBase = 0.0;  // Temperatura base inicial`
`float tempAnterior = 0.0;  // Última temperatura medida`

`// Variables de LEDs de estado`
`int ledRojo = 9;   // LED de alarma (rojo)`
`int ledVerde = 10; // LED de estado normal (verde)`
`int ledAzul = 11;  // LED de advertencia (azul)`

`// Variables de estado`
`bool buzzerActive = false; // Estado del buzzer (activado o no)`

`// Variables dinámicas de detección de gas`
`float gas_base = 0.0;  // Valor base del sensor de gas al iniciar`
`float GAS_WARNING, GAS_THRESHOLD; // Umbrales de advertencia (20%) y alarma (30%)`

`// Función para verificar si hay fuego en función de los sensores`
`bool checkFire(float tempC, int gasValue, int flameValue, String &reason) {`
    `bool fireDetected = false;`
    `reason = "";`

    `// Verificar si la temperatura ha aumentado más del umbral de detección`
    `if (tempC - tempBase >= TEMP_INCREMENTO_UMBRAL) {`
        `Serial.println("ALERTA: Incremento rápido de temperatura!");`
        `fireDetected = true;`
        `reason = "Aum temp.";`
    `}`
    `tempAnterior = tempC;`

    `// Verificar si la concentración de gas supera el umbral de alarma`
    `if (gasValue >= GAS_THRESHOLD) {`
        `Serial.println("ALERTA: Gas detectado!");`
        `fireDetected = true;`
        `reason = "Gas";`
    `} else if (gasValue >= GAS_WARNING) {`
        `Serial.println("ADVERTENCIA: Aumento de gas");`
        `reason = "Adv. Gas";`
    `}`

    `// Verificar si se ha detectado fuego con el sensor de llama`
    `if (flameValue <= FLAME_DETECTED) {`
        `Serial.println("ALERTA: Llama detectada!");`
        `fireDetected = true;`
        `reason = "Fuego directo";`
    `}`

    `// Control de LEDs y buzzer en función de la detección`
    `if (fireDetected) {`
        `digitalWrite(ledRojo, HIGH);  // Activar LED rojo`
        `digitalWrite(ledVerde, LOW);  // Apagar LED verde`
        `digitalWrite(ledAzul, LOW);   // Apagar LED azul`
        `digitalWrite(BUZZER_PIN, HIGH); // Activar buzzer`
        `buzzerActive = true;`
    `} else if (gasValue >= GAS_WARNING) { // Advertencia sin activar alarma completa`
        `digitalWrite(ledRojo, LOW);`
        `digitalWrite(ledVerde, LOW);`
        `digitalWrite(ledAzul, HIGH);   // Encender LED azul como advertencia`
        `digitalWrite(BUZZER_PIN, LOW); // Mantener buzzer apagado`
        `buzzerActive = false;`
    `} else { // Estado normal`
        `digitalWrite(ledRojo, LOW);`
        `digitalWrite(ledVerde, HIGH);  // Encender LED verde (estado normal)`
        `digitalWrite(ledAzul, LOW);`
        `digitalWrite(BUZZER_PIN, LOW); // Mantener buzzer apagado`
        `buzzerActive = false;`
    `}`

    `return fireDetected;`
`}`

`void setup() {`
    `// Configuración de pines`
    `pinMode(ledRojo, OUTPUT);`
    `pinMode(ledVerde, OUTPUT);`
    `pinMode(ledAzul, OUTPUT);`
    `pinMode(BUZZER_PIN, OUTPUT);`
    `pinMode(HUMIDITY_SENSOR_PIN, INPUT);`
    `pinMode(GAS_SENSOR_PIN, INPUT);`
    `pinMode(FLAME_SENSOR_PIN, INPUT);`

    `Serial.begin(9600);`
    `sensors.begin();`
    `lcd.init();`
    `lcd.backlight();  // Encender la luz de fondo del LCD`
    `digitalWrite(BUZZER_PIN, LOW); // Asegurar que el buzzer comienza apagado`

    `// Leer la temperatura base después de estabilizar el sensor`
    `delay(500);`
    `sensors.requestTemperatures();`
    `tempBase = sensors.getTempCByIndex(0);`
    `tempAnterior = tempBase;`
    `Serial.print("Temperatura base registrada: ");`
    `Serial.print(tempBase);`
    `Serial.println(" °C");`

    `// Leer el valor base del gas y calcular umbrales dinámicos`
    `gas_base = analogRead(GAS_SENSOR_PIN);`
    `GAS_WARNING = gas_base * 1.2;  // Advertencia a partir del 20% de aumento`
    `GAS_THRESHOLD = gas_base * 1.3; // Alarma a partir del 30% de aumento`

    `Serial.print("Valor base de gas registrado: ");`
    `Serial.println(gas_base);`
    `Serial.print("Umbral de advertencia: ");`
    `Serial.println(GAS_WARNING);`
    `Serial.print("Umbral de alarma: ");`
    `Serial.println(GAS_THRESHOLD);`
`}`

`void loop() {`
    `// Lectura de sensores`
    `sensors.requestTemperatures();`
    `float tempC = sensors.getTempCByIndex(0);`
    `int gasValue = analogRead(GAS_SENSOR_PIN);`
    `int humidityValue = analogRead(HUMIDITY_SENSOR_PIN);`
    `int flameValue = analogRead(FLAME_SENSOR_PIN);`
    `String fireReason = "Ninguna";`

    `// Evaluar si hay fuego o advertencia de gas`
    `bool fireDetected = checkFire(tempC, gasValue, flameValue, fireReason);`

    `// Mostrar en el monitor serie`
    `Serial.print("Temp: ");`
    `Serial.print(tempC);`
    `Serial.println(" °C");`
    `Serial.print("Gas: ");`
    `Serial.print(gasValue);`
    `Serial.print("Flame: ");`
    `Serial.println(flameValue <= FLAME_DETECTED ? "Llama detectada!" : "No hay llama.");`

    `// Mostrar en LCD`
    `lcd.clear();`
    `lcd.setCursor(0, 0);`
    `lcd.print("Temp: ");`
    `lcd.print(tempC);`
    `lcd.print("C");`

    `lcd.setCursor(0, 1);`
    `if (fireDetected) {`
        `lcd.print("ALERTA: ");`
        `lcd.print(fireReason);`
    `} else if (gasValue >= GAS_WARNING) {`
        `lcd.print("ADVERTENCIA GAS");`
    `} else {`
        `lcd.print("Gas:");`
        `lcd.print(gasValue);`
        `lcd.print(" Hum:");`
        `lcd.print(humidityValue);`
    `}`

    `delay(500); // Espera antes de la siguiente lectura`
`}`



## Explicación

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

![image](https://github.com/user-attachments/assets/29e30c5b-d2aa-4f5e-bf7d-0270db1103b5)


![image](https://github.com/user-attachments/assets/5848e38b-a728-403b-ab1f-0ee37ae96daf)


![image](https://github.com/user-attachments/assets/b0e3d237-d720-4252-bc99-e84211be0007)

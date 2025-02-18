## Trabajo Futuro
El desarrollo de este sistema IoT para la detección temprana de incendios en los cerros orientales de Bogotá ha sentado una base sólida para la monitorización ambiental en tiempo real. Sin embargo, existen múltiples mejoras y expansiones que podrían aumentar su eficiencia, precisión y escalabilidad. A continuación, se detallan algunas direcciones clave para el trabajo futuro.

## Implementación de Comunicación Remota

** Objetivo:** Ampliar la funcionalidad del sistema permitiendo la transmisión de alertas a dispositivos remotos.

* **Incorporar módulos de comunicación:**

 > Uso de LoRa para transmitir datos en largas distancias sin necesidad de internet.
 > Implementación de un módulo GSM (SIM800L o similar) para enviar alertas vía SMS.
 > Integración con WiFi (ESP32) o Bluetooth para conexión con dispositivos móviles cercanos.

* ** Desarrollo de una plataforma web o aplicación móvil:**

 > Visualización en tiempo real de las mediciones.
 > Notificaciones automáticas en caso de detectar anomalías.
 > Registro de datos históricos para análisis de tendencias.

## Mejora en la Precisión y Calibración de Sensores
** Objetivo:** Optimizar la detección de incendios mediante una mejor calibración y selección de sensores.

 >  Sensores más especializados: Reemplazo del MQ-2 por sensores específicos de CO (MQ-7) y CO₂ (MG811) para una medición más precisa de gases de combustión.

 > Uso de cámaras térmicas o sensores infrarrojos para detectar temperaturas anormales con mayor exactitud.

## Optimización del Consumo Energético

**Objetivo:** Aumentar la autonomía del sistema para su implementación en entornos remotos sin acceso a electricidad.

 > Implementación de energía solar: Integración de paneles solares pequeños para alimentar el sistema de manera autónoma.
 > Uso de baterías recargables (Li-Ion o Li-Po) con circuitos de carga inteligente.
 
 ## Integración con Inteligencia Artificial (IA) y Machine Learning
** Objetivo:** Mejorar la detección de incendios mediante algoritmos inteligentes que analicen patrones y predigan riesgos.

> Entrenamiento de modelos predictivos: Análisis de datos históricos de temperatura, humedad y gases para predecir condiciones propensas a incendios.
Uso de modelos de Machine Learning (ML) para reducir falsas alarmas y mejorar la precisión del sistema.
> Automatización del proceso de alerta: Algoritmos de reconocimiento de patrones que aprendan de eventos pasados.
Ajuste dinámico de umbrales en función de las condiciones ambientales en tiempo real.



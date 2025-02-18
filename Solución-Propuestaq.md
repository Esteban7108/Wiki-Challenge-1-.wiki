restricciones de diseño identificadas (técnicas, económicas, regulatorias, de espacio, escalabilidad, temporales, etc.), arquitectura propuesta (i.e. diagrama de bloques (hardware y software)), desarrollo teórico modular: criterios de diseño establecidos, diagrama(s) de UML de la solución y de cada módulo software desarrollado, esquemático de hardware diseñados, estándares de diseño de ingeniería aplicadas. 

# Solución Propuesta

Nuestra solución consiste en el desarrollo de un sistema IoT basado en un microcontrolador que monitorea en tiempo real las condiciones ambientales de los cerros orientales de Bogotá para detectar incendios de manera temprana. Utilizamos sensores de temperatura, gas, humedad y detección de llama para recolectar datos y procesarlos en un algoritmo de decisión. Si se detecta un aumento significativo de temperatura, presencia de humo o gases peligrosos, el sistema activa alarmas visuales y sonoras en el lugar del incidente, notificando a las autoridades locales sin depender de redes de comunicación externas. Este enfoque permite una respuesta rápida y eficiente para minimizar los daños ambientales y proteger a las comunidades cercanas.

## Restricciones de Diseño:

Se optó por el uso exclusivo de Arduino, evitando otros microcontroladores y manteniendo una comunicación in situ, sin conexión a internet. La notificación de alarmas o alertas se realiza mediante un buzzer o una pantalla LCD. En cuanto a las restricciones económicas, utilizamos únicamente los elementos proporcionados en clase, incluyendo cables, sensores (humedad, gas, flama y temperatura) y actuadores (buzzer y LCD), evitando así la compra de nuevos componentes. Además, ya contábamos con un Arduino, lo que facilitó su implementación. Durante el desarrollo, enfrentamos dificultades relacionadas con el entorno de pruebas en el laboratorio, así como con el tiempo disponible tanto dentro como fuera del aula para completar el proyecto.

Diagrama de Bloques


![Diagrama de bloquesFInal](https://github.com/user-attachments/assets/38e3686c-e992-4afa-a9d2-98a6259ee56c)



![DiagramaDeBloques2Final](https://github.com/user-attachments/assets/a324e945-744e-4266-9cbd-087c38facd92)


![Imagen de WhatsApp 2025-02-17 a las 19 34 22_dd7b9a0f](https://github.com/user-attachments/assets/3aee1162-a304-4a88-ad4d-a174540eea54)


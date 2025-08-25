# Protocolo de Pruebas del Sistema de Monitoreo (ESP32 + MPU6050 + Sensor de Humedad + LCD)

Este documento describe de manera detallada el proceso de pruebas realizado sobre el sistema de monitoreo basado en ESP32, que integra un sensor inercial MPU6050, un sensor de humedad de suelo HW-080, un LCD de 16x2, además de un sistema de alertas mediante LEDs y buzzer.  

El objetivo de las pruebas es validar el funcionamiento de cada módulo, la integración de todos los componentes y la respuesta del sistema frente a condiciones preventivas y de emergencia.

---

## Metodología de Prueba

El protocolo se diseñó bajo un enfoque incremental y modular, siguiendo buenas prácticas de ingeniería de software y sistemas embebidos.

- Pruebas individuales por módulo  
  Cada sensor y actuador fue validado de manera aislada, con un código mínimo de prueba. Una vez confirmada su funcionalidad, se integró al sistema principal.

- Pruebas de integración  
  Se fueron añadiendo los componentes en conjunto: primero sensores, luego actuadores, y finalmente la lógica de estado.  
  Se monitoreó el consumo de recursos (memoria y tiempo de ejecución) para verificar estabilidad.

- Pruebas en condiciones controladas  
  Se simularon diferentes escenarios de humedad e inclinación de manera artificial, con instrumentos de referencia como transportador y recipientes con diferentes niveles de agua en el suelo.  
  Se observó la respuesta del sistema a cambios graduales y abruptos.

- Validación de criterios de aceptación  
  Cada prueba se comparó contra valores esperados definidos en los umbrales de programación. Se registraron los resultados, documentando si coincidían con el comportamiento previsto.

---

## Estándares de Diseño y Codificación

Durante el desarrollo se siguieron los siguientes estándares:

- MISRA-C aplicado al estilo Arduino/C++  
  Uso de tipos de datos definidos (uint8_t, int16_t, float) para asegurar portabilidad y consistencia.  
  Evitar conversiones implícitas y asegurar inicialización de todas las variables.

- Buenas prácticas de programación en sistemas embebidos  
  Nombres descriptivos en variables y funciones.  
  Separación entre constantes de hardware, umbrales de operación y variables de cálculo.  
  Uso de comentarios explicativos en bloques críticos de código.  
  Evitar bloqueos mediante delay excesivos, priorizando temporización con millis.

- Normas de documentación IEEE 829 para pruebas  
  Estructura del protocolo de pruebas con objetivos, metodología, casos de prueba, resultados y conclusiones.  

---

## Validación en Simulador

Previo al montaje físico, se realizó una validación del sistema en el simulador **Wokwi**, empleando un **ESP32 Devkit V4** como microcontrolador virtual.

<img width="1050" height="572" alt="image" src="https://github.com/user-attachments/assets/5f718368-2625-40a0-a90c-f2da1dcee675" />


Es importante aclarar que en el montaje físico se utilizó un **ESP32 Devkit V1**, lo que introduce diferencias en la configuración de pines, ya que la disposición física no coincide exactamente entre ambas versiones. Durante la simulación se mapearon los pines de acuerdo al Devkit V4, mientras que en hardware fue necesario ajustar el código para adaptarlo a los pines disponibles en el Devkit V1. Tras una investigación más profunda, se descubrió que es posible generar el simulador con la versión física DevKitV1, pero ya es un aspecto a mejorar para el futuro.

Otro aspecto importante es que **Wokwi no dispone del sensor de humedad HW-080 en su librería de componentes**, por lo que se implementó la lógica de humedad a través de un potenciómetro, simulando así las variaciones de humedad en el suelo.  

Enlace directo al simulador:  
[Proyecto Wokwi - ESP32 con MPU6050 y simulación de humedad](https://wokwi.com/projects/439547778867806209)  

Objetivos de la simulación:  
- Verificar la comunicación I2C entre el ESP32 y el MPU6050 en un entorno virtual.  
- Probar la correcta activación de LEDs y buzzer ante diferentes entradas simuladas de humedad e inclinación.  
- Confirmar la visualización de estados en el LCD de 16x2 con mensajes dinámicos.  
- Identificar errores de conexión o lógica antes de ensamblar el prototipo físico.  

Resultados esperados:  
- La simulación debía reproducir fielmente los cambios de estado (Normal, Preventivo, Emergencia).  
- Los periféricos virtuales (LEDs y buzzer) debían responder en sincronía con las condiciones programadas.  
- El LCD debía mostrar los mensajes previstos de manera clara y legible.  

Conclusión de la simulación:  
La validación previa en Wokwi permitió detectar ajustes en el mapeo de pines y en la lógica de inicialización de periféricos antes del montaje real. Este paso redujo significativamente el tiempo de depuración en hardware y aseguró una transición más confiable hacia las pruebas físicas.

---

## Configuración Experimental

Para la implementación física se utilizó un **ESP32 Devkit V1**, conectado a los siguientes elementos:

- Sensor de movimiento e inclinación MPU6050 (módulo HW-080).  
- Sensor de humedad de suelo HW-080.  
- Pantalla LCD 16x2 mediante interfaz paralela.  
- LEDs indicadores (Normal, Preventivo, Emergencia).  
- Buzzer piezoeléctrico.  

El código fue desarrollado en Arduino IDE, empleando un filtro complementario para la fusión de datos entre el acelerómetro y el giroscopio, con el fin de mejorar la estimación de los ángulos de inclinación y reducir la deriva acumulada por el giroscopio.  

Durante la calibración inicial, el sistema obtiene valores promedio en reposo para compensar los offsets de aceleración y rotación. Posteriormente, en el bucle de operación, se realizan lecturas periódicas de los sensores, que se almacenan en buffers circulares para calcular promedios y minimizar el ruido.  

Se establecieron umbrales diferenciados para condiciones preventivas y de emergencia, tanto en inclinación como en movimiento y humedad. Las señales de alerta se activan mediante la pantalla LCD, el buzzer y los LEDs de estado, diferenciando claramente entre riesgo moderado y emergencia.  

El MPU6050 (HW-080) presenta un margen de error típico en la medición del acelerómetro de aproximadamente ±0.05 g y en el giroscopio de ±0.5°/s, lo que limita la sensibilidad mínima del sistema. Por este motivo, los umbrales de inclinación y movimiento se definieron con un rango de tolerancia mayor al error esperado para evitar falsas alarmas.  

El sensor de humedad HW-080 puede presentar ruido eléctrico en condiciones de vibración o variaciones bruscas de temperatura, por lo que las lecturas deben ser filtradas y validadas con intervalos de muestreo adecuados.

---

## Resultados y Análisis

El sistema logró detectar de manera confiable condiciones anómalas de inclinación y humedad. Durante las pruebas en reposo, el error angular se mantuvo dentro de ±2°, coherente con las especificaciones del MPU6050. En presencia de movimientos bruscos, el filtro complementario permitió una recuperación rápida de la estabilidad en las lecturas, reduciendo el efecto de la deriva.  

En el caso del sensor de humedad, se obtuvo un rango de operación estable, aunque se observaron variaciones mínimas por ruido eléctrico y resolución limitada del conversor ADC del ESP32. Los umbrales de humedad se ajustaron de forma que las fluctuaciones menores no generaran falsas alertas.  

El análisis demostró que las alertas preventivas se activan de forma adecuada cuando se sobrepasan los límites de inclinación moderada o humedad intermedia, mientras que las emergencias se identifican solo cuando las condiciones exceden significativamente dichos valores. Esto confirma que la inclusión del margen de error del MPU6050 y del módulo HW-080 fue determinante para asegurar la robustez del sistema.  

En conclusión, el prototipo cumple con los objetivos de detección temprana de condiciones de riesgo, mostrando un desempeño confiable y estable en diferentes escenarios de prueba, siempre considerando las restricciones de precisión propias de los sensores empleados.

# Autoevaluación Protocolo de Pruebas

El equipo llevó a cabo un proceso de validación sistemático del sistema de monitoreo, siguiendo una metodología progresiva que inició en simulación y culminó con pruebas en hardware real. En la fase inicial se utilizaron entornos virtuales para verificar la lógica de programación, la comunicación entre dispositivos y la activación de alertas. Esta etapa permitió identificar y corregir errores de integración antes de pasar al montaje físico.

Posteriormente, en la validación experimental con el ESP32 y los sensores reales, se realizaron pruebas unitarias y de integración. El uso de un filtro complementario para combinar las lecturas del acelerómetro y el giroscopio resultó fundamental, pues permitió mejorar la estimación del ángulo de inclinación y mitigar el efecto del drift. Asimismo, se definieron umbrales diferenciados para alertas preventivas y de emergencia, lo cual otorgó mayor confiabilidad a la lógica de decisión del sistema.

No obstante, las pruebas también evidenciaron limitaciones importantes. En varios casos se detectaron falsas lecturas provocadas por vibraciones externas, como el paso de vehículos o personas cerca del montaje, que podían ser interpretadas como movimientos significativos del terreno. Esta situación resaltó la necesidad de realizar más iteraciones de prueba en condiciones variadas y de implementar técnicas adicionales de filtrado y validación cruzada entre sensores.

En conclusión, el protocolo de pruebas permitió demostrar la viabilidad del sistema y la capacidad de los sensores para generar información valiosa en escenarios de riesgo. Sin embargo, la autoevaluación del equipo reconoce que es necesario profundizar en estrategias de reducción de falsas alarmas, ya sea mediante calibraciones más finas, algoritmos de detección más robustos o el diseño de pruebas en escenarios controlados y de campo más exigentes. De este modo, el sistema podría evolucionar hacia un nivel superior de confiabilidad y aplicabilidad en contextos reales de emergencia. 

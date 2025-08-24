## Configuración Experimental

Para la implementación del sistema se utilizó un microcontrolador ESP32 conectado al sensor de movimiento e inclinación MPU6050 (módulo HW-080), una pantalla LCD 16x2 para la visualización de estados, un sensor de humedad de suelo, además de indicadores de alerta compuestos por LEDs y un buzzer piezoeléctrico.  

El código fue desarrollado en Arduino IDE, empleando un filtro complementario para la fusión de datos entre el acelerómetro y el giroscopio, con el fin de mejorar la estimación de los ángulos de inclinación y reducir la deriva acumulada por el giroscopio.  

Durante la calibración inicial, el sistema obtiene valores promedio en reposo para compensar los offsets de aceleración y rotación. Posteriormente, en el bucle de operación, se realizan lecturas periódicas de los sensores, que se almacenan en buffers circulares para calcular promedios y minimizar el ruido.  

Se establecieron umbrales diferenciados para condiciones preventivas y de emergencia, tanto en inclinación como en movimiento y humedad. Las señales de alerta se activan mediante la pantalla LCD, el buzzer y los LEDs de estado, diferenciando claramente entre riesgo moderado y emergencia.  

Es importante destacar que el MPU6050 (HW-080) presenta un margen de error típico en la medición del acelerómetro de aproximadamente ±0.05 g y en el giroscopio de ±0.5°/s, lo que limita la sensibilidad mínima del sistema. Por este motivo, los umbrales de inclinación y movimiento se definieron con un rango de tolerancia mayor al error esperado para evitar falsas alarmas. Asimismo, el sensor HW-080 puede presentar ruido eléctrico en condiciones de vibración o variaciones bruscas de temperatura, por lo que las lecturas deben ser filtradas y validadas con intervalos de muestreo adecuados.

## Resultados y Análisis

El sistema logró detectar de manera confiable condiciones anómalas de inclinación y humedad. Durante las pruebas en reposo, el error angular se mantuvo dentro de ±2°, coherente con las especificaciones del MPU6050. En presencia de movimientos bruscos, el filtro complementario permitió una recuperación rápida de la estabilidad en las lecturas, reduciendo el efecto de la deriva.  

En el caso del sensor de humedad, se obtuvo un rango de operación estable, aunque se observaron variaciones mínimas por ruido eléctrico y resolución limitada del conversor ADC del ESP32. Los umbrales de humedad se ajustaron de forma que las fluctuaciones menores no generaran falsas alertas.  

El análisis demostró que las alertas preventivas se activan de forma adecuada cuando se sobrepasan los límites de inclinación moderada o humedad intermedia, mientras que las emergencias se identifican solo cuando las condiciones exceden significativamente dichos valores. Esto confirma que la inclusión del margen de error del MPU6050 y del módulo HW-080 fue determinante para asegurar la robustez del sistema.  

En conclusión, el prototipo cumple con los objetivos de detección temprana de condiciones de riesgo, mostrando un desempeño confiable y estable en diferentes escenarios de prueba, siempre considerando las restricciones de precisión propias de los sensores empleados.

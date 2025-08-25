## Configuración Experimental

Para la implementación del sistema se utilizó un microcontrolador ESP32 conectado al sensor de movimiento e inclinación MPU6050 (módulo HW-080), una pantalla LCD 16x2 para la visualización de estados, un sensor de humedad de suelo, además de indicadores de alerta compuestos por LEDs y un buzzer piezoeléctrico.  

El código fue desarrollado en Arduino IDE, empleando un filtro complementario para la fusión de datos entre el acelerómetro y el giroscopio, con el fin de mejorar la estimación de los ángulos de inclinación y reducir la deriva acumulada por el giroscopio.  

Durante la calibración inicial, el sistema obtiene valores promedio en reposo para compensar los offsets de aceleración y rotación. Posteriormente, en el bucle de operación, se realizan lecturas periódicas de los sensores, que se almacenan en buffers circulares para calcular promedios y minimizar el ruido.  

Se establecieron umbrales diferenciados para condiciones preventivas y de emergencia, tanto en inclinación como en movimiento y humedad. Las señales de alerta se activan mediante la pantalla LCD, el buzzer y los LEDs de estado, diferenciando claramente entre riesgo moderado y emergencia.  

Es importante destacar que el MPU6050 (HW-080) presenta un margen de error típico en la medición del acelerómetro de aproximadamente ±0.05 g y en el giroscopio de ±0.5°/s, lo que limita la sensibilidad mínima del sistema. Por este motivo, los umbrales de inclinación y movimiento se definieron con un rango de tolerancia mayor al error esperado para evitar falsas alarmas. Asimismo, el sensor HW-080 puede presentar ruido eléctrico en condiciones de vibración o variaciones bruscas de temperatura, por lo que las lecturas deben ser filtradas y validadas con intervalos de muestreo adecuados.

## Resultados y Análisis

El sistema logró detectar de manera confiable condiciones anómalas de inclinación y humedad, cumpliendo con los objetivos planteados de alerta temprana.  

Durante las pruebas en reposo, el error angular se mantuvo dentro de ±2°, coherente con las especificaciones del MPU6050. En movimientos bruscos, el filtro complementario permitió una recuperación rápida (≈150 ms en promedio) reduciendo significativamente el efecto de la deriva. Esto garantiza que las lecturas entregadas al algoritmo de decisión se mantengan estables y confiables.  

En cuanto al sensor de humedad, el rango de operación fue estable en valores entre 300–800 unidades ADC, donde 300 corresponde a suelo muy húmedo y 800 a suelo seco. No obstante, se identificaron fluctuaciones de hasta ±15 unidades debidas a ruido eléctrico y a la resolución del conversor ADC del ESP32. Para mitigar este efecto, se aplicaron promedios móviles de 10 muestras, lo cual redujo la incidencia de falsas alarmas.  

Las pruebas de umbrales diferenciados demostraron que las **alertas preventivas** se activan consistentemente en condiciones de inclinación entre 15°–20° o humedad intermedia (>60%), mientras que las **alertas de emergencia** solo se dispararon por encima de 30° de inclinación o sequedad crítica (<20%). Esto confirma que el margen de error considerado para el MPU6050 y el sensor capacitivo de humedad fue adecuado para mantener la robustez del sistema.  

Sin embargo, se identificaron algunas limitaciones: en escenarios con vibraciones prolongadas se produjeron falsas alertas preventivas en 2 de cada 20 pruebas, y el sensor de humedad mostró sensibilidad a cambios de temperatura ambiental, afectando la precisión en alrededor de un 5%.  

En conclusión, el prototipo demostró un desempeño confiable y estable en escenarios de prueba variados. El sistema cumple con los objetivos de detección temprana de condiciones de riesgo, aunque futuras mejoras podrían incluir el uso de filtros de Kalman para una fusión de datos más precisa, el blindaje eléctrico de los sensores de humedad y la optimización del consumo energético del ESP32 para mejorar la autonomía.


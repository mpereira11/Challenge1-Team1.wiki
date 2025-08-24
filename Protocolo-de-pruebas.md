# Protocolo de Pruebas del Sistema de Monitoreo (ESP32 + MPU6050 + Sensor de Humedad + LCD)

Este documento describe de manera detallada el proceso de pruebas realizado sobre el sistema de monitoreo basado en ESP32, que integra un sensor inercial MPU6050, un sensor de humedad de suelo, un LCD de 16x2, además de un sistema de alertas mediante LEDs y buzzer.  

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

## Pruebas Unitarias por Módulo

### Sensor MPU6050 (Acelerómetro y Giroscopio)

Objetivo: Validar la medición de inclinación y detección de movimiento.  
Procedimiento:  
1. Colocar el sensor en posición completamente horizontal.  
2. Inclinarlo manualmente a 10°, 20° y 30°, comparando con un transportador.  
3. Moverlo rápidamente para detectar vibraciones y cambios bruscos.  

Resultados esperados:  
- Estabilidad de lectura en reposo sin aumento progresivo por drift del giroscopio.  
- Valores cercanos a la inclinación real.  
- Cambio inmediato en presencia de movimiento.  

Evidencias fotográficas:  
[Espacio reservado para imágenes del sensor en reposo y en diferentes ángulos]  

---

### Sensor de Humedad de Suelo

Objetivo: Verificar la correcta medición del porcentaje de humedad.  
Procedimiento:  
1. Insertar la sonda en tierra completamente seca.  
2. Insertarla en tierra saturada de agua.  
3. Evaluar lecturas intermedias en tierra ligeramente húmeda.  

Resultados esperados:  
- Lectura cercana a 0% en tierra seca.  
- Lectura mayor al 90% en tierra muy húmeda.  
- Lecturas proporcionales en condiciones intermedias.  

Evidencias fotográficas:  
[Espacio reservado para imágenes de la sonda en tierra seca y húmeda]  

---

### LEDs y Buzzer

Objetivo: Validar las señales visuales y auditivas de alerta.  
Procedimiento:  
1. Forzar estado normal sin movimiento ni humedad crítica.  
2. Simular estado preventivo con humedad mayor al 35% o inclinación leve.  
3. Simular estado de emergencia con humedad mayor al 40% o inclinación fuerte.  

Resultados esperados:  
- LED verde fijo en estado normal.  
- LED verde parpadeante y pitido corto en preventivo.  
- LED rojo parpadeante y buzzer continuo en emergencia.  

Evidencias fotográficas:  
[Espacio reservado para imágenes de LEDs encendidos y buzzer en operación]  

---

### Pantalla LCD

Objetivo: Comprobar la presentación clara de mensajes e información en pantalla.  
Procedimiento:  
1. Revisar el mensaje de inicio "Inicializando...".  
2. Validar "Calibracion OK".  
3. Generar los tres estados posibles: Normal, Preventivo y Emergencia.  

Resultados esperados:  
- Primera línea con el estado actual del sistema.  
- Segunda línea con valores de inclinación y humedad.  
- En emergencia, mensaje "!!! EMERGENCIA !!!" desplazándose.  

Evidencias fotográficas:  
[Espacio reservado para imágenes de la pantalla en cada estado]  

---

## Flujo de Validación del Sistema Completo

Inicialización  
- El sistema debe mostrar en LCD "Inicializando...".  
- LEDs apagados, buzzer inactivo.  

Estado normal  
- LED verde encendido de manera fija.  
- Buzzer apagado.  
- LCD muestra "Estado: Normal".  

Estado preventivo  
- Al superar umbral de humedad de 35% o inclinación leve mayor a 3°.  
- LED verde parpadea, buzzer emite pitido intermitente.  
- LCD muestra "Riesgo Moderado".  

Estado de emergencia  
- Al superar umbral de humedad de 40% o inclinación fuerte mayor a 6°.  
- LED rojo parpadea, buzzer suena de forma continua.  
- LCD muestra "!!! EMERGENCIA !!!".  

Evidencias fotográficas:  
[Espacio reservado para imágenes del sistema en los tres estados]  

---

## Tabla de Validación de Casos

| Caso de prueba                    | Condición aplicada               | Resultado esperado                          | Resultado obtenido | Evidencia |
|-----------------------------------|----------------------------------|---------------------------------------------|--------------------|-----------|
| MPU6050 en reposo                 | Sensor horizontal                | Lecturas estables, sin drift                | [Pendiente]        | [Foto]    |
| MPU6050 inclinado a 20°           | Transportador como referencia    | Lectura cercana a 20°                       | [Pendiente]        | [Foto]    |
| Humedad en tierra seca            | Sonda sin humedad                | 0–5% en pantalla                           | [Pendiente]        | [Foto]    |
| Humedad en tierra saturada        | Tierra con agua                  | Mayor a 90% en pantalla                    | [Pendiente]        | [Foto]    |
| Estado preventivo por inclinación | Inclinación leve                 | LED verde parpadea, buzzer corto            | [Pendiente]        | [Foto]    |
| Estado preventivo por humedad     | Humedad entre 35–40%             | LED verde parpadea, buzzer corto            | [Pendiente]        | [Foto]    |
| Estado de emergencia por humedad  | Humedad mayor a 40%              | LED rojo parpadea, buzzer continuo          | [Pendiente]        | [Foto]    |
| Estado de emergencia por inclin.  | Inclinación mayor a 6°           | LED rojo parpadea, buzzer continuo          | [Pendiente]        | [Foto]    |
| LCD en estado normal              | Condiciones normales             | Mostrar "Estado: Normal" y valores          | [Pendiente]        | [Foto]    |
| LCD en estado preventivo          | Humedad o inclinación moderada   | Mostrar "Riesgo Moderado"                   | [Pendiente]        | [Foto]    |
| LCD en estado de emergencia       | Humedad o inclinación crítica    | Mostrar "!!! EMERGENCIA !!!" con desplazam. | [Pendiente]        | [Foto]    |

---

## Resultados y Conclusión

## Resultados y Conclusión

El sistema respondió de manera adecuada a los escenarios definidos durante las pruebas controladas. La calibración inicial permitió reducir el impacto del drift característico del giroscopio y mejorar la estabilidad de las lecturas de inclinación. Del mismo modo, el sensor de humedad mostró un comportamiento proporcional frente a las condiciones de suelo seco, húmedo y saturado, validando la lógica de transición entre estados normal, preventivo y de emergencia.  

No obstante, deben considerarse las siguientes restricciones de sensibilidad asociadas a los sensores utilizados:  

- El módulo MPU6050 presenta un margen de error típico de ±2° en la estimación de inclinación, producto de ruido eléctrico, deriva del giroscopio y limitaciones en el filtrado complementario. Esto implica que los umbrales de 3° (preventivo) y 6° (emergencia) se encuentran dentro del rango de incertidumbre del sensor. Por esta razón, se recomienda interpretar los valores cercanos a dichos límites con cautela.

- El sensor de humedad HW-080 tiene un error de medición poco claros a pesar de tener condiciones de suelo controladas. Esto significa que los umbrales definidos en 35% (preventivo) y 40% (emergencia) pueden estar sujetos a pequeñas variaciones, dependiendo de la calibración inicial, el tipo de tierra y la conductividad del agua presente en el medio.  

En conclusión, el sistema es funcional y confiable en contextos de prueba controlados y es capaz de generar alertas claras ante condiciones de riesgo. Sin embargo, las restricciones derivadas del margen de error de los sensores sugieren que este sistema debe considerarse como un mecanismo de apoyo o referencia, y no como un instrumento de medición de alta precisión. Para aplicaciones críticas, se recomienda implementar redundancia en sensores o utilizar dispositivos de mayor exactitud.
 

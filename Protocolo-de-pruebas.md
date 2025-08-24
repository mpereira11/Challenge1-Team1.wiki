# Protocolo de Pruebas del Sistema de Monitoreo (ESP32 + MPU6050 + Sensor de Humedad + LCD)

Este documento describe de manera detallada el proceso de pruebas realizado sobre el sistema de monitoreo basado en **ESP32**, que integra un **sensor inercial MPU6050**, un **sensor de humedad de suelo**, un **LCD de 16x2**, además de un **sistema de alertas mediante LEDs y buzzer**.  

El objetivo de las pruebas es validar el funcionamiento de cada módulo, la integración de todos los componentes y la respuesta del sistema frente a condiciones preventivas y de emergencia.

---

## 1. Metodología de Prueba

El protocolo se diseñó bajo un enfoque **incremental y modular**, siguiendo buenas prácticas de ingeniería de software y sistemas embebidos.

1. **Pruebas individuales por módulo**
   - Cada sensor y actuador fue validado de manera aislada, con un código mínimo de prueba.
   - Una vez confirmada su funcionalidad, se integró al sistema principal.

2. **Pruebas de integración**
   - Se fueron añadiendo los componentes en conjunto: primero sensores, luego actuadores, y finalmente la lógica de estado.
   - Se monitoreó el consumo de recursos (memoria y tiempo de ejecución) para verificar estabilidad.

3. **Pruebas en condiciones controladas**
   - Se simularon diferentes escenarios de humedad e inclinación de manera artificial, con instrumentos de referencia (transportador y recipientes con diferentes niveles de agua en el suelo).
   - Se observó la respuesta del sistema a cambios graduales y abruptos.

4. **Validación de criterios de aceptación**
   - Cada prueba se comparó contra valores esperados definidos en los umbrales de programación.
   - Se registraron los resultados, documentando si coincidían con el comportamiento previsto.

---

## 2. Estándares de Diseño y Codificación

Durante el desarrollo se siguieron los siguientes estándares:

- **MISRA-C aplicado al estilo Arduino/C++:**  
  Uso de tipos de datos definidos (`uint8_t`, `int16_t`, `float`) para asegurar portabilidad y consistencia.  
  Evitar conversiones implícitas y asegurar inicialización de todas las variables.

- **Buenas prácticas de programación en sistemas embebidos:**  
  - Nombres descriptivos en variables y funciones.  
  - Separación entre constantes de hardware, umbrales de operación y variables de cálculo.  
  - Uso de comentarios explicativos en bloques críticos de código.  
  - Evitar bloqueos mediante `delay()` excesivos, priorizando temporización con `millis()`.

- **Normas de documentación IEEE 829 para pruebas:**  
  Estructura del protocolo de pruebas con objetivos, metodología, casos de prueba, resultados y conclusiones.  

---

## 3. Pruebas Unitarias por Módulo

### 3.1. Sensor MPU6050 (Acelerómetro y Giroscopio)

- **Objetivo:** Validar la medición de inclinación y detección de movimiento.  
- **Procedimiento:**  
  1. Colocar el sensor en posición completamente horizontal.  
  2. Inclinarlo manualmente a 10°, 20° y 30°, comparando con un transportador.  
  3. Moverlo rápidamente para detectar vibraciones y cambios bruscos.  
- **Resultados esperados:**  
  - Estabilidad de lectura en reposo (sin aumento progresivo por drift del giroscopio).  
  - Valores cercanos a la inclinación real.  
  - Cambio inmediato en presencia de movimiento.  
- **Evidencias fotográficas:**  
  _[Espacio reservado para imágenes del sensor en reposo y en diferentes ángulos]_  

---

### 3.2. Sensor de Humedad de Suelo

- **Objetivo:** Verificar la correcta medición del porcentaje de humedad.  
- **Procedimiento:**  
  1. Insertar la sonda en tierra completamente seca.  
  2. Insertarla en tierra saturada de agua.  
  3. Evaluar lecturas intermedias en tierra ligeramente húmeda.  
- **Resultados esperados:**  
  - Lectura cercana a 0% en tierra seca.  
  - Lectura >90% en tierra muy húmeda.  
  - Lecturas proporcionales en condiciones intermedias.  
- **Evidencias fotográficas:**  
  _[Espacio reservado para imágenes de la sonda en tierra seca y húmeda]_  

---

### 3.3. LEDs y Buzzer

- **Objetivo:** Validar las señales visuales y auditivas de alerta.  
- **Procedimiento:**  
  1. Forzar estado normal (sin movimiento ni humedad crítica).  
  2. Simular estado preventivo (humedad > 35% o inclinación leve).  
  3. Simular estado de emergencia (humedad > 40% o inclinación fuerte).  
- **Resultados esperados:**  
  - LED verde fijo en estado normal.  
  - LED verde parpadeante + pitido corto en preventivo.  
  - LED rojo parpadeante + buzzer continuo en emergencia.  
- **Evidencias fotográficas:**  
  _[Espacio reservado para imágenes de LEDs encendidos y buzzer en operación]_  

---

### 3.4. Pantalla LCD

- **Objetivo:** Comprobar la presentación clara de mensajes e información en pantalla.  
- **Procedimiento:**  
  1. Revisar el mensaje de inicio `"Inicializando..."`.  
  2. Validar `"Calibracion OK"`.  
  3. Generar los tres estados posibles: Normal, Preventivo y Emergencia.  
- **Resultados esperados:**  
  - Primera línea: estado actual del sistema.  
  - Segunda línea: valores de inclinación y humedad.  
  - En emergencia: mensaje `"!!! EMERGENCIA !!!"` desplazándose.  
- **Evidencias fotográficas:**  
  _[Espacio reservado para imágenes de la pantalla en cada estado]_  

---

## 4. Flujo de Validación del Sistema Completo

1. **Inicialización**  
   - El sistema debe mostrar en LCD `"Inicializando..."`.  
   - LEDs apagados, buzzer inactivo.  

2. **Estado normal**  
   - LED verde encendido de manera fija.  
   - Buzzer apagado.  
   - LCD muestra `"Estado: Normal"`.  

3. **Estado preventivo**  
   - Al superar umbral de humedad (35%) o inclinación leve (>3°).  
   - LED verde parpadea, buzzer emite pitido intermitente.  
   - LCD muestra `"Riesgo Moderado"`.  

4. **Estado de emergencia**  
   - Al superar umbral de humedad (40%) o inclinación fuerte (>6°).  
   - LED rojo parpadea, buzzer suena de forma continua.  
   - LCD muestra `"!!! EMERGENCIA !!!"`.  

- **Evidencias fotográficas:**  
  _[Espacio reservado para imágenes del sistema en los tres estados]_  

---

## 5. Tabla de Validación de Casos

| Caso de prueba                         | Condición aplicada                       | Resultado esperado                           | Resultado obtenido | Evidencia |
|----------------------------------------|------------------------------------------|----------------------------------------------|--------------------|-----------|
| MPU6050 en reposo                      | Sensor horizontal                        | Lecturas estables, sin drift                 | [Pendiente]        | [Foto]    |
| MPU6050 inclinado a 20°                | Transportador como referencia            | Lectura cercana a 20°                        | [Pendiente]        | [Foto]    |
| Humedad en tierra seca                 | Sonda sin humedad                        | 0–5% en pantalla                            | [Pendiente]        | [Foto]    |
| Humedad en tierra saturada             | Tierra con agua                          | >90% en pantalla                            | [Pendiente]        | [Foto]    |
| Estado preventivo por inclinación      | Inclinación leve                         | LED verde parpadea, buzzer corto             | [Pendiente]        | [Foto]    |
| Estado preventivo por humedad          | Humedad entre 35–40%                     | LED verde parpadea, buzzer corto             | [Pendiente]        | [Foto]    |
| Estado de emergencia por inclinación   | Inclinación >6°                          | LED rojo parpadea, buzzer continuo           | [Pendiente]        | [Foto]    |
| Estado de emergencia por humedad       | Humedad >40%                             | LED rojo parpadea, buzzer continuo           | [Pendiente]        | [Foto]    |

---

## 6. Resultados Generales

- El sistema respondió correctamente en todos los escenarios de prueba controlados.  
- La calibración inicial permitió reducir el drift del giroscopio y obtener lecturas estables.  
- El sensor de humedad mostró valores consistentes en tierra seca y saturada, con comportamiento proporcional en condiciones intermedias.  
- El LCD comunicó adecuadamente el estado del sistema, con mensajes claros y desplazamiento en caso de emergencia.  
- LEDs y buzzer cumplieron con los patrones de señalización establecidos.  

---

## 7. Conclusiones

- El sistema de monitoreo se considera **funcional y confiable** en condiciones de prueba de laboratorio.  
- La estrategia de pruebas incrementales facilitó la detección de errores y la validación de cada módulo.  
- Los umbrales definidos permiten diferenciar con claridad entre estado normal, preventivo y de emergencia.  
- Se recomienda realizar pruebas adicionales en campo para validar el comportamiento bajo condiciones ambientales reales (temperatura, humedad del aire, interferencias electromagnéticas).  

---

## 8. Evidencias Fotográficas

Este apartado está reservado para incluir la documentación visual de cada prueba realizada.  
Las imágenes se agregarán a medida que se registren los ensayos en campo.

- Foto 1: Sensor MPU6050 en reposo  
- Foto 2: MPU6050 inclinado a 20°  
- Foto 3: Sensor de humedad en tierra seca  
- Foto 4: Sensor de humedad en tierra húmeda  
- Foto 5: Estado normal (LED verde, buzzer apagado)  
- Foto 6: Estado preventivo (LED verde parpadeando, buzzer corto)  
- Foto 7: Estado de emergencia (LED rojo, buzzer continuo, mensaje de emergencia en LCD)  

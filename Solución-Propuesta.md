## **Restricciones de diseño**

**Técnicas:**
- Microcontrolador permitido: ESP32 o Arduino UNO (se descarta Raspberry Pi por restricción del reto).
- Mínimo 3 señales independientes: inclinación, humedad del suelo y vibración.
- Notificación **in situ**: alarma física (buzzer + luz LED) y pantalla LCD/OLED para visualización en tiempo real.
- Sin uso de comunicación por red (Internet, WiFi, LoRa, etc.).

**Económicas:**
- Bajo costo y fácil adquisición de componentes en el mercado local.
- Prioridad por sensores y actuadores de bajo consumo y alta disponibilidad.

**Regulatorias:**
- Cumplir normativas de seguridad eléctrica y manipulación de dispositivos electrónicos.
- Uso de voltajes seguros (máximo 12V DC).

**De espacio:**
- Montaje compacto para poder instalar el prototipo en un área reducida (caja plástica estanca).

**Escalabilidad:**
- Posibilidad de añadir más sensores (ej. presión de poros, temperatura) sin rediseñar toda la arquitectura.
- Compatibilidad con almacenamiento local de datos para futuras integraciones.

**Temporales:**
- Diseño, armado y pruebas en un plazo de 2 semanas antes de la entrega (25/08/2025).

---

## Arquitectura propuesta

**Diagrama de bloques de hardware y software:**

<img width="937" height="453" alt="image" src="https://github.com/user-attachments/assets/d56dbc19-c85d-4d45-931d-c41af8e729c7" />

**Descripción:**
- **Sensores:** miden inclinación (MPU6050), humedad del suelo (sensor capacitivo), vibración (SW-420) y opcional lluvia (YL-83).
- **Microcontrolador:** procesa las señales y aplica la lógica de fusión.
- **Actuadores:** buzzer y luz LED para alerta sonora y visual; LCD/OLED para mostrar valores.
- **Alimentación:** batería recargable o adaptador de corriente.

---

## Desarrollo teórico modular

El sistema se divide en 4 módulos principales:

1. **Módulo de adquisición de datos:**  
   - Lee datos en tiempo real de cada sensor.  
   - Aplica filtrado básico para reducir ruido.

2. **Módulo de procesamiento y lógica de fusión:**  
   - Evalúa si cada variable excede su umbral predefinido.  
   - Si **al menos 2 de 3 señales** cumplen condición → se activa alerta.

3. **Módulo de notificación local:**  
   - Activa buzzer y LED de alerta.  
   - Muestra en pantalla mensaje de riesgo y valores de sensores.

4. **Módulo de alimentación y gestión de energía:**  
   - Distribuye voltaje seguro a todos los componentes.  
   - Garantiza operación continua.

---

## Criterios de diseño

- **Robustez:** minimizar falsas alarmas mediante lógica de fusión.
- **Visibilidad:** alertas visuales y sonoras claramente perceptibles.
- **Bajo consumo:** optimizar lectura de sensores y uso de actuadores.
- **Facilidad de montaje:** uso de componentes modulares y cableado claro.
- **Seguridad eléctrica:** voltajes bajos y aislamiento adecuado.

---

## Diagramas UML

### Diagrama de Caso de Uso

<img width="521" height="338" alt="image_2025-08-11_152735311" src="https://github.com/user-attachments/assets/b866e8d0-8dd9-4793-a1d1-b2ebbb1068b1" />

### Diagrama de Actividades

<img width="391" height="587" alt="Diagrama de Actividades Challenge IoT" src="https://github.com/user-attachments/assets/d24c5717-ef45-4067-86cf-5ed3a34e5138" />

### Diagrama de Secuencia

<img width="889" height="443" alt="image" src="https://github.com/user-attachments/assets/b200ea68-0988-4ac1-9c9c-092f1d5adb66" />

### Diagrama de Componentes

<img width="1289" height="355" alt="image" src="https://github.com/user-attachments/assets/90a020cb-0fda-42e3-86c5-c6afaac1866c" />

## Estándares de diseño

- **Normas de cableado:** uso de colores estándar (rojo = VCC, negro = GND, amarillo/verde = señal) para evitar errores de conexión.
- **Documentación del código:** comentarios siguiendo el estándar Doxygen para facilitar la comprensión y mantenimiento.
- **Estructura modular del software:** cada funcionalidad se encuentra en funciones separadas (lectura de sensores, procesamiento, notificación).
- **Protección física:** caja estanca IP65 para evitar ingreso de polvo y agua en condiciones de campo.
- **Seguridad eléctrica:** uso de reguladores de voltaje y fusibles para proteger los componentes.
- **Buenas prácticas IoT:** calibración inicial de sensores antes del despliegue, validación de umbrales periódica.

---

### Notas sobre los diagramas UML

- **Caso de Uso:** describe las interacciones principales del técnico con el sistema, incluyendo lectura de datos, evaluación de condiciones y activación/desactivación de alertas.
- **Diagrama de Actividades:** detalla el flujo lógico desde la adquisición de datos hasta la decisión de activar o no la alerta.
- **Diagrama de Secuencia:** muestra la interacción temporal entre los módulos sensores, la lógica de fusión y los actuadores.
- **Diagrama de Componentes:** presenta la estructura física y lógica del sistema, evidenciando cómo se interconectan sensores, microcontrolador y actuadores.

---

### Cierre de la sección
La solución propuesta integra una arquitectura de hardware robusta con un diseño de software modular, capaz de detectar y procesar múltiples señales críticas en tiempo real. El cumplimiento de estándares de diseño asegura seguridad, mantenibilidad y escalabilidad, alineándose con las restricciones y objetivos del reto planteado.


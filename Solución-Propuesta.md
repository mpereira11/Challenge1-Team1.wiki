## **Restricciones de diseño**

**Técnicas:**
- Microcontrolador permitido: ESP32, Intel Galileo, Arduino UNO (se descarta Raspberry Pi por restricción del reto).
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

<img width="716" height="453" alt="image" src="https://github.com/user-attachments/assets/33a0e9aa-cad3-4bbd-9bcb-7a195a641a45" />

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

<img width="966" height="355" alt="image" src="https://github.com/user-attachments/assets/05fb33ce-1d8f-444c-ba39-f05dc64efe0f" />

## Estándares de diseño

En esta sección se establecen los estándares de diseño aplicados al prototipo tanto en hardware como en software, con el fin de garantizar seguridad, mantenibilidad y escalabilidad.

---

### Estándares de diseño – Hardware

- **Normas de cableado:**  
  Uso de colores estándar para las conexiones:  
  - Rojo = VCC  
  - Negro = GND  
  - Amarillo/Verde = señal  
  > Referencia: IEC 60446 – Basic and safety principles for man-machine interface, marking and identification.

- **Protección eléctrica:**  
  Implementación de reguladores de voltaje (ej. AMS1117 5V/3.3V) y fusibles para proteger los componentes.  
  > Referencia: IEEE Std 1100 – Recommended Practice for Powering and Grounding Electronic Equipment.

- **Montaje físico:**  
  Uso de cajas estancas con grado de protección IP65 para soportar polvo y humedad en campo.  
  > Referencia: IEC 60529 – Degrees of protection provided by enclosures (IP Code).

- **Buenas prácticas de PCB/Protoboard:**  
  - Minimizar cruces de cables.  
  - Mantener distancias cortas entre sensores y MCU.  
  - Separar líneas de señal de las de potencia.  
  > Referencia: IPC-2221 – Generic Standard on Printed Board Design.

---

### Estándares de diseño – Software

- **Documentación del código:**  
  Uso de comentarios estructurados siguiendo el estándar *Doxygen* para facilitar la autogeneración de documentación.  
  > Referencia: Doxygen Manual.

- **Modularidad del programa:**  
  Separar funciones principales:  
  - Lectura de sensores  
  - Lógica de fusión  
  - Notificación local (buzzer, LED, pantalla)  
  > Referencia: IEEE 829 – Standard for Software Test Documentation.

- **Buenas prácticas de programación embebida:**  
  - Uso de interrupciones en lugar de polling cuando sea posible.  
  - Implementación de modos de bajo consumo del microcontrolador.  
  > Referencia: MISRA C Guidelines for Embedded Systems.

- **Gestión de errores y depuración:**  
  - Mensajes de estado en la pantalla LCD/OLED.  
  - Logs a través del puerto serial.  
  > Referencia: ISO/IEC/IEEE 24765 – Systems and software engineering vocabulary.

---

### Referencias

- IEC 60446 – Basic and safety principles for man-machine interface, marking and identification.  
- IEEE Std 1100 – Recommended Practice for Powering and Grounding Electronic Equipment.  
- IEC 60529 – Degrees of protection provided by enclosures (IP Code).  
- IPC-2221 – Generic Standard on Printed Board Design.  
- Doxygen Manual.  
- IEEE 829 – Standard for Software Test Documentation.  
- MISRA C Guidelines for Embedded Systems.  
- ISO/IEC/IEEE 24765 – Systems and software engineering vocabulary.

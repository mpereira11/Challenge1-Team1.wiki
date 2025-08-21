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

## Estándares de diseño

El diseño del prototipo se desarrolló siguiendo estándares reconocidos en ingeniería de hardware y software, con el fin de garantizar **seguridad, mantenibilidad, eficiencia y confiabilidad** en su implementación.

---

### Estándares de diseño – Hardware

- **Normas de cableado:**  
  Uso de colores estándar para las conexiones:  
  - Rojo = VCC  
  - Negro = GND  
  - Amarillo/Verde = señal  
  > Referencia: [Normas y estándares de cableado estructurado](https://dspace.uazuay.edu.ec/bitstream/datos/2166/1/05286.pdf)

- **Protección eléctrica:**  
  Implementación de reguladores de voltaje (ej. AMS1117 5V/3.3V) y fusibles para proteger los componentes.  
  > Referencia: [IEEE Std 1100 – Recommended Practice for Powering and Grounding Electronic Equipment](http://www2.elo.utfsm.cl/~ipd411/archivos/apuntes/Std%201100-2005_01638205.pdf)

- **Montaje físico:**  
  
  > Referencia:

- **Buenas prácticas de PCB/Protoboard:**  
  - Minimizar cruces de cables.  
  - Mantener distancias cortas entre sensores y MCU.  
  - Separar líneas de señal de las de potencia.  
  > Referencia: [IPC-2221 – Generic Standard on Printed Board Design](https://www-eng.lbl.gov/~shuman/NEXT/CURRENT_DESIGN/TP/MATERIALS/IPC-2221A(L).pdf)

---

### Estándares de diseño – Software

El desarrollo del firmware embebido debe seguir principios que garanticen **claridad, mantenibilidad, eficiencia y confiabilidad**. A continuación, se presentan los estándares aplicados:

---

#### Documentación del código

La documentación del firmware embebido es fundamental para la **mantenibilidad y escalabilidad** del sistema. Un código bien documentado permite comprender rápidamente las funciones, parámetros y el flujo general del programa.

Buenas prácticas implementadas:  
- Comentarios estructurados siguiendo el estándar **Doxygen**, permitiendo generar documentación automática (funciones, variables, retornos).  
- Encabezados en cada módulo explicando su propósito y responsabilidades.  
- Comentarios en puntos críticos (ej. lógica de fusión y activación de alertas).  
- Uso de convenciones de estilo consistentes: nombres descriptivos de variables, indentación uniforme y separación clara de secciones.

> Referencias:  
> - Lozano Ruiz, J. A. (2022). *Lineamientos de documentación de código para proyectos de software*. Universidad Distrital. [Repositorio UDistrital](https://repository.udistrital.edu.co/server/api/core/bitstreams/495e3caa-2234-4edf-8fb1-fc311db97767/content)  
> - Narváez-Narváez, D. (2023). *Deuda de la documentación en el desarrollo ágil de software*. SciELO. [Enlace](https://www.redalyc.org/journal/5043/504375197009/)  
> - ISO/IEC/IEEE 24765:2017 – *Systems and software engineering — Vocabulary*. [ISO](https://www.iso.org/obp/ui/en/#iso:std:71952:en)

---

#### Modularidad del programa

El software se estructuró en un enfoque **modular**, con bloques bien definidos que facilitan pruebas unitarias, mantenibilidad y escalabilidad.  

Módulos principales:  
- **Lectura de sensores:** adquisición de datos en tiempo real desde MPU6050 (inclinación/vibración), sensor de humedad y sensor de lluvia.  
- **Lógica de fusión:** procesamiento de datos, comparación con umbrales y decisión de alerta.  
- **Notificación local:** activación de buzzer, LED y mensajes en pantalla LCD/OLED.

> Referencia: [IEEE 829 – Standard for Software Test Documentation](https://standards.ieee.org/ieee/829/3787)

---

#### Buenas prácticas de programación embebida

Para garantizar eficiencia y confiabilidad, se aplicaron prácticas de programación específicas para sistemas embebidos:

- **Uso de interrupciones en lugar de polling:** el microcontrolador reacciona a eventos sin consumir recursos de manera continua.  
- **Modos de bajo consumo:** el ESP32/Arduino entra en *sleep mode* durante inactividad, optimizando autonomía energética.  
- **Temporizadores y watchdog:** temporizadores internos para sincronización y watchdog para reinicio en caso de bloqueo.  
- **Uso de variables volátiles y estructuras claras:** asegura lectura confiable de datos en tiempo real.

> Referencia: Galeano, G. *Programación de sistemas embebidos en C*. (Libro).

---

#### Gestión de errores y depuración

El sistema debe detectar y notificar fallos de manera local para garantizar confiabilidad. Se implementaron los siguientes mecanismos:  

- **Mensajes en pantalla LCD/OLED:** muestran estados (“Monitoreo normal”, “Alerta activada”).  
- **Logs vía puerto serial:** permite depuración en herramientas como Arduino IDE o PuTTY.  
- **Indicadores de error en actuadores:** patrones diferenciados en buzzer para distinguir fallos de hardware de una alerta real.  
- **Gestión de excepciones:** reinicio automático con *watchdog timer* en caso de bloqueo.  

> Referencia: [ISO/IEC/IEEE 24765:2017 – Systems and software engineering — Vocabulary](https://www.iso.org/obp/ui/en/#iso:std:71952:en)

---

### Referencias

- Normas y estándares de cableado estructurado.  
- IEEE Std 1100 – Recommended Practice for Powering and Grounding Electronic Equipment.  
-   
- IPC-2221 – Generic Standard on Printed Board Design.  
- Lozano Ruiz, J. A. (2022). *Lineamientos de documentación de código para proyectos de software*. Universidad Distrital.  
- Narváez-Narváez, D. (2023). *Deuda de la documentación en el desarrollo ágil de software*. SciELO.  
- ISO/IEC/IEEE 24765:2017 – *Systems and software engineering — Vocabulary*.  
- IEEE 829 – Standard for Software Test Documentation.  
- Galeano, G. *Programación de sistemas embebidos en C*.  


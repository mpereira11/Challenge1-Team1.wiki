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

---

## Estándares de diseño

El diseño del prototipo se desarrolló siguiendo estándares reconocidos en ingeniería de hardware y software, con el fin de garantizar **seguridad, mantenibilidad, eficiencia y confiabilidad** en su implementación.

---

## Estándares de diseño

---

### Estándares de diseño – Hardware

- **Normas de cableado:**  
  Uso de colores estándar para las conexiones:  
  - Rojo = VCC  
  - Negro = GND  
  - Amarillo/Verde = señal  
  > Referencia: [Normas y estándares de cableado estructurado](https://dspace.uazuay.edu.ec/bitstream/datos/2166/1/05286.pdf)

---

- **Protección eléctrica:**  
  Implementación de reguladores de voltaje (ej. AMS1117 5V/3.3V) y fusibles para proteger los componentes.  
  > Referencia: [IEEE Std 1100 – Recommended Practice for Powering and Grounding Electronic Equipment](http://www2.elo.utfsm.cl/~ipd411/archivos/apuntes/Std%201100-2005_01638205.pdf)

---

- **Montaje físico y selección de materiales:**  
  Para asegurar que el prototipo sea robusto, funcional y adecuado para entornos reales, se adoptaron buenas prácticas de diseño físico basadas en literatura académica especializada en construcción de prototipos didácticos embebidos.

  - **Compactibilidad y confiabilidad:** materiales ligeros y resistentes (ej. acrílico o aluminio) que permitan una estructura estable y duradera.  
  - **Selección adecuada de materiales:** criterios técnicos, estéticos y de uso prolongado, evitando equipos frágiles o desechables.  
  - **Distribución eficiente del espacio:** disposición ordenada de módulos (sensores, actuadores, MCU) para facilitar montaje y mantenimiento.  
  - **Documentación y manual de operación:** guías claras para montaje, operación y mantenimiento.  

  Estas buenas prácticas están respaldadas por Bohórquez et al. (2012), quienes destacan la importancia del montaje físico en prototipos autónomos utilizados en laboratorios de física.  

  > Referencia:  
  > Bohórquez, L., Martínez, S., & Gallego, H. A. (2012). *Diseño y construcción de un prototipo autónomo para la práctica experimental de laboratorios de física*. Scientia et Technica, 17(52), 155–164. Universidad Tecnológica de Pereira. [Disponible en Redalyc](https://www.redalyc.org/pdf/849/84925149022.pdf)

---

- **Buenas prácticas de PCB/Protoboard:**  
  - Minimizar cruces de cables.  
  - Mantener distancias cortas entre sensores y MCU.  
  - Separar líneas de señal de las de potencia.  
  > Referencia: [IPC-2221 – Generic Standard on Printed Board Design](https://www-eng.lbl.gov/~shuman/NEXT/CURRENT_DESIGN/TP/MATERIALS/IPC-2221A(L).pdf)

---

### Estándares de diseño – Software

El desarrollo del firmware embebido sigue principios que garantizan **claridad, mantenibilidad, eficiencia y confiabilidad**.  

---

#### Documentación del código

La documentación es fundamental para la **mantenibilidad y escalabilidad** del sistema.  

Prácticas aplicadas:  
- Comentarios estructurados con **Doxygen** para documentación automática.  
- Encabezados en cada módulo con descripción de propósito y responsabilidades.  
- Comentarios en puntos críticos (ej. lógica de fusión).  
- Estilo de código consistente: nombres descriptivos, indentación uniforme y separación clara de secciones.  

> Referencias:  
> - Lozano Ruiz, J. A. (2022). *Lineamientos de documentación de código para proyectos de software*. Universidad Distrital. [Repositorio UDistrital](https://repository.udistrital.edu.co/server/api/core/bitstreams/495e3caa-2234-4edf-8fb1-fc311db97767/content)  
> - Narváez-Narváez, D. (2023). *Deuda de la documentación en el desarrollo ágil de software*. SciELO. [Enlace](https://www.redalyc.org/journal/5043/504375197009/)  
> - ISO/IEC/IEEE 24765:2017 – *Systems and software engineering — Vocabulary*. [ISO](https://www.iso.org/obp/ui/en/#iso:std:71952:en)

---

#### Modularidad del programa

El software sigue un enfoque **modular**, facilitando pruebas unitarias, mantenibilidad y escalabilidad.  

Módulos principales:  
- **Lectura de sensores**: adquisición de datos en tiempo real (MPU6050 y sensor de humedad).  
- **Lógica de fusión**: procesamiento y decisión de alerta.  
- **Notificación local**: buzzer, LED y pantalla LCD/OLED.  

> Referencia: [IEEE 829 – Standard for Software Test Documentation](https://standards.ieee.org/ieee/829/3787)

---

#### Buenas prácticas de programación embebida

Prácticas aplicadas:  
- **Interrupciones en lugar de polling** para mejorar eficiencia.  
- **Modos de bajo consumo** (ej. sleep mode en ESP32).  
- **Temporizadores y watchdog** para evitar bloqueos.  
- **Variables volátiles y estructuras claras** para garantizar lectura confiable en tiempo real.  

> Referencia: Galeano, G. *Programación de sistemas embebidos en C*. (Libro).  

---

#### Gestión de errores y depuración

Mecanismos implementados:  
- **Mensajes en LCD/OLED** con estados del sistema.  
- **Logs por puerto serial** para pruebas y depuración.  
- **Indicadores de error en buzzer** con patrones diferenciados.  
- **Reinicio automático con watchdog timer** en caso de bloqueo.  

> Referencia: [ISO/IEC/IEEE 24765:2017 – Systems and software engineering — Vocabulary](https://www.iso.org/obp/ui/en/#iso:std:71952:en)

---

### Referencias

- Normas y estándares de cableado estructurado.  
- IEEE Std 1100 – Recommended Practice for Powering and Grounding Electronic Equipment.  
- Bohórquez, L., Martínez, S., & Gallego, H. A. (2012). *Diseño y construcción de un prototipo autónomo para la práctica experimental de laboratorios de física*. Scientia et Technica, 17(52), 155–164.  
- IPC-2221 – Generic Standard on Printed Board Design.  
- Lozano Ruiz, J. A. (2022). *Lineamientos de documentación de código para proyectos de software*. Universidad Distrital.  
- Narváez-Narváez, D. (2023). *Deuda de la documentación en el desarrollo ágil de software*. SciELO.  
- ISO/IEC/IEEE 24765:2017 – *Systems and software engineering — Vocabulary*.  
- IEEE 829 – Standard for Software Test Documentation.  
- Galeano, G. *Programación de sistemas embebidos en C*.  



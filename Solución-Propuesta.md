## Restricciones de diseño

**Técnicas:**
- Microcontrolador permitido: ESP32 o Arduino UNO (se descarta Raspberry Pi por restricción del reto).
- Mínimo 3 señales independientes: inclinación, humedad del suelo y vibración (opcional: intensidad de lluvia).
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

![Diagrama de bloques](../assets/diagrama_prototipo_iot.png)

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

@startuml
actor "Técnico / Usuario local" as Usuario

rectangle "Sistema de Alerta Temprana" {
  usecase "Leer sensores" as UC1
  usecase "Evaluar condiciones" as UC2
  usecase "Activar alerta" as UC3
  usecase "Desactivar alerta" as UC4
}

Usuario --> UC1
Usuario --> UC2
Usuario --> UC3
Usuario --> UC4

UC3 --> UC1 : Incluye
UC3 --> UC2 : Incluye
UC4 --> UC2 : Incluye
@enduml

### Diagrama de Actividades

@startuml
start

:Leer sensores;
:Aplicar lógica de fusión;

if (¿2 de 3 condiciones críticas?) then (Sí)
  :Activar alerta;
  :Encender buzzer;
  :Encender luz;
  :Mostrar mensaje en pantalla;
else (No)
  :Continuar monitoreo;
endif

if (¿Condiciones seguras?) then (Sí)
  :Desactivar alerta;
else (No)
  :Mantener alerta;
endif

stop
@enduml

## Estándares de diseño

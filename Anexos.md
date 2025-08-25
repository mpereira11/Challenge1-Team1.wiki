## Codigos Diagramas UML

### Diagrama de bloques

```
@startuml
skinparam componentStyle rectangle

package "Sensores" {
  [Sensor de Humedad\n(Capacitivo)]
  [Sensor de Inclinación y Vibración\n(MPU6050 - Acelerómetro)]
}

[Microcontrolador\nESP32]

package "Lógica de Fusión" {
  [Algoritmo de Evaluación\n(Condiciones de alerta)]
}

package "Salidas in situ" {
  [Buzzer]
  [Luz LED]
  [Pantalla LCD/OLED]
}

[Fuente de Energía\n(Batería / Adaptador)]

' Conexiones Sensores → Microcontrolador
[Sensor de Humedad\n(Capacitivo)] --> [Microcontrolador\nESP32]
[Sensor de Inclinación y Vibración\n(MPU6050 - Acelerómetro)] --> [Microcontrolador\nESP32]

' Microcontrolador → Lógica → Actuadores
[Microcontrolador\nESP32] --> [Algoritmo de Evaluación\n(Condiciones de alerta)]
[Algoritmo de Evaluación\n(Condiciones de alerta)] --> [Buzzer]
[Algoritmo de Evaluación\n(Condiciones de alerta)] --> [Luz LED]
[Algoritmo de Evaluación\n(Condiciones de alerta)] --> [Pantalla LCD/OLED]

' Fuente de Energía → MCU y Actuadores
[Fuente de Energía\n(Batería / Adaptador)] --> [Microcontrolador\nESP32]
[Fuente de Energía\n(Batería / Adaptador)] --> [Buzzer]
[Fuente de Energía\n(Batería / Adaptador)] --> [Luz LED]
[Fuente de Energía\n(Batería / Adaptador)] --> [Pantalla LCD/OLED]

@enduml
```

### Diagrama de Caso de Uso

```
@startuml
left to right direction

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

UC3 .> UC1 : <<include>>
UC3 .> UC2 : <<include>>
UC4 .> UC2 : <<include>>
@enduml

```

### Diagrama de Actividades

```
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
```

### Diagrama de Secuencia

```
@startuml
actor "Técnico / Usuario local" as Usuario
participant "Módulo Sensores" as Sensores
participant "Microcontrolador\n(Lógica de fusión)" as MCU
participant "Actuadores\n(Buzzer/Luz/Pantalla)" as Actuadores

Usuario -> Sensores : Inicia monitoreo
Sensores -> MCU : Enviar datos de inclinación, humedad, vibración
MCU -> MCU : Evaluar condiciones críticas

alt 2 o más condiciones críticas
    MCU -> Actuadores : Activar alerta
    Actuadores -> Usuario : Notificar riesgo
else Condiciones normales
    MCU -> Actuadores : Mantener estado
end

Usuario -> Actuadores : Verifica y confirma estado
@enduml

```

### Diagrama de Componentes

```
@startuml
package "Sistema de Alerta Temprana" {
  
  [Microcontrolador\n(ESP32 / Arduino UNO)] as MCU
  [Módulo Sensores] as Sensores
  [Módulo Actuadores] as Actuadores
  [Módulo Alimentación] as Alimentacion
  [Pantalla LCD/OLED] as Pantalla

  component "Sensor de Inclinación y Vibración\n(MPU6050)" as SensorMPU
  component "Sensor de Humedad\n(Capacitivo)" as SensorHum

  component "Buzzer" as Buzzer
  component "Luz LED" as LED
}

' Conexiones de sensores al microcontrolador
SensorMPU --> MCU
SensorHum --> MCU
SensorLluvia --> MCU

' Conexiones del microcontrolador a actuadores
MCU --> Buzzer
MCU --> LED
MCU --> Pantalla

' Alimentación a todos los módulos
Alimentacion --> MCU
Alimentacion --> Buzzer
Alimentacion --> LED
Alimentacion --> Sensores
@enduml

```

## Datasheets y Guías electrónica
* [MPU-6000.PDF](https://github.com/user-attachments/files/21961645/MPU-6000.PDF)
* [HW-080 GUIDE PROJECT.pdf](https://github.com/user-attachments/files/21961646/HW-080.GUIDE.PROJECT.pdf)
* [MANUAL-BASICO-NODEMCU-ESP32-ARDUINO.pdf](https://github.com/user-attachments/files/21961647/MANUAL-BASICO-NODEMCU-ESP32-ARDUINO.pdf)

## Documentos de Apoyo
[Investigación_Consensus.pdf](https://github.com/user-attachments/files/21961886/En_un_sistema_de_monitoreo_de_deslizamientos_que_u.pdf)

---
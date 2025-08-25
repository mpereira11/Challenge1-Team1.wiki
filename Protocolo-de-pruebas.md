# Protocolo de Pruebas del Sistema de Monitoreo (ESP32 + MPU6050 + Sensor de Humedad + LCD)

Este documento describe de manera detallada el proceso de pruebas realizado sobre el sistema de monitoreo basado en ESP32, que integra un sensor inercial MPU6050, un sensor de humedad de suelo HW-080, un LCD de 16x2, además de un sistema de alertas mediante LEDs y buzzer.  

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

## Validación en Simulador

Previo al montaje físico, se realizó una validación del sistema en el simulador **Wokwi**, empleando un **ESP32 Devkit V4** como microcontrolador virtual.
### Esquema de interconexión simulador

<img width="1250" height="772" alt="image" src="https://github.com/user-attachments/assets/5f718368-2625-40a0-a90c-f2da1dcee675" />

### Código de simulación

```
#include <Wire.h>
#include <MPU6050.h>
#include <LiquidCrystal.h>
#include <Arduino.h>

// -------------------- Pines originales del simulador --------------------
// LCD 16x2
const uint8_t PIN_RS = 19;
const uint8_t PIN_EN = 23;
const uint8_t PIN_D4 = 18;
const uint8_t PIN_D5 = 17;
const uint8_t PIN_D6 = 16;
const uint8_t PIN_D7 = 4;

// LEDs y buzzer
const uint8_t PIN_LED_ROJO = 25;
const uint8_t PIN_LED_VERDE = 26;
const uint8_t PIN_BUZZER = 27;

// Potenciómetro en lugar de H-080
const uint8_t PIN_POT = 35;

// -------------------- LCD --------------------
LiquidCrystal lcd(PIN_RS, PIN_EN, PIN_D4, PIN_D5, PIN_D6, PIN_D7);
const int LCD_WIDTH = 16;

// -------------------- MPU6050 --------------------
MPU6050 mpu;
int16_t ax_raw, ay_raw, az_raw;
int16_t gx_raw, gy_raw, gz_raw;
float ax_offset = 0, ay_offset = 0, az_offset = 0;
float gx_offset = 0, gy_offset = 0, gz_offset = 0;
float angleX = 0, angleY = 0, angleZ = 0;
bool hayMovimiento = false;
float a_total = 0;

// -------------------- Buffers y temporización --------------------
const uint8_t LECTURAS_POR_SEG = 10;
float bufferX[LECTURAS_POR_SEG] = {0};
float bufferY[LECTURAS_POR_SEG] = {0};
uint8_t indice = 0;
unsigned long lastLectura = 0;
unsigned long lastPromedio = 0;
unsigned long lastHumedadRefresh = 0;
unsigned long lastPitidoPreventivo = 0;
unsigned long lastCambioFila = 0;
unsigned long lastScroll = 0;
unsigned long lastParpadeo = 0;

const unsigned long INTERVALO_HUMEDAD = 1000;
const unsigned long INTERVALO_PITIDO = 2000;
const unsigned long DURACION_PITIDO = 200;
const unsigned long INTERVALO_CAMBIO = 2000;
const unsigned long SCROLL_INTERVAL = 400;
const unsigned long INTERVALO_PARPADEO_EMERGENCIA = 300;
const unsigned long INTERVALO_PARPADEO_PREVENTIVA = 1000;

bool mostrarHumedad = true;
bool ledState = false;
static int scrollOffset = 0;

int16_t ultimoX = 0;
int16_t ultimoY = 0;
int humedadPct = 0;

// -------------------- Umbrales --------------------
const float UMBRAL_MOVIMIENTO_PREVENTIVO = 0.03;
const float UMBRAL_MOVIMIENTO_EMERGENCIA = 0.06;
const int16_t UMBRAL_INCLINACION_PREVENTIVO = 3;
const int16_t UMBRAL_INCLINACION_EMERGENCIA = 6;
const uint8_t UMBRAL_HUMEDAD_PREVENTIVO = 35;
const uint8_t UMBRAL_HUMEDAD_EMERGENCIA = 40;

// -------------------- Prototipos --------------------
void calibrarSensores();
void leerMPU();
void actualizarLCD(bool alertaPreventiva, bool alertaEmergencia);

// -------------------- Setup --------------------
void setup() {
  Serial.begin(115200);
  lcd.begin(16,2);
  lcd.print("Inicializando...");
  
  Wire.begin(); // Wokwi usa pines I2C por defecto
  mpu.initialize();
  if (!mpu.testConnection()) {
    lcd.clear();
    lcd.print("Error MPU6050");
    while(1);
  }

  pinMode(PIN_LED_ROJO, OUTPUT);
  pinMode(PIN_LED_VERDE, OUTPUT);
  pinMode(PIN_BUZZER, OUTPUT);

  calibrarSensores();

  lcd.clear();
  lcd.print("Sensor listo");
  delay(1000);
  lcd.clear();
}

// -------------------- Loop --------------------
void loop() {
  unsigned long now = millis();

  // ---- Leer MPU a 10 Hz ----
  if (now - lastLectura >= (1000 / LECTURAS_POR_SEG)) {
    lastLectura = now;
    leerMPU();
  }

  // ---- Calcular promedio ángulos 1 s ----
  if (now - lastPromedio >= 1000) {
    lastPromedio = now;
    float sumaX = 0, sumaY = 0;
    for (uint8_t i = 0; i < LECTURAS_POR_SEG; i++) {
      sumaX += bufferX[i];
      sumaY += bufferY[i];
    }
    ultimoX = round(sumaX / LECTURAS_POR_SEG);
    ultimoY = round(sumaY / LECTURAS_POR_SEG);
  }

  // ---- Leer potenciómetro cada 1 s ----
  if (now - lastHumedadRefresh >= INTERVALO_HUMEDAD) {
    int lectura = analogRead(PIN_POT); 
    humedadPct = map(lectura, 0, 4095, 0, 100); // 0-100%
    lastHumedadRefresh = now;
  }

  // ---- Lógica alertas ----
  bool alertaPreventiva = false;
  bool alertaEmergencia = false;

  if ((humedadPct > UMBRAL_HUMEDAD_PREVENTIVO) ||
      (abs(ultimoX) > UMBRAL_INCLINACION_PREVENTIVO) ||
      (abs(ultimoY) > UMBRAL_INCLINACION_PREVENTIVO) ||
      hayMovimiento) {
    alertaPreventiva = true;
  }

  if ((abs(ultimoX) > UMBRAL_INCLINACION_EMERGENCIA) ||
      (abs(ultimoY) > UMBRAL_INCLINACION_EMERGENCIA) ||
      (hayMovimiento && abs(a_total-1.0) > UMBRAL_MOVIMIENTO_EMERGENCIA)) {
    alertaEmergencia = true;
    alertaPreventiva = false;
  }

  // ---- LEDs y buzzer ----
  if (alertaEmergencia) {
    if (now - lastParpadeo >= INTERVALO_PARPADEO_EMERGENCIA) {
      ledState = !ledState;
      digitalWrite(PIN_LED_ROJO, ledState ? HIGH : LOW);
      lastParpadeo = now;
    }
    digitalWrite(PIN_LED_VERDE, LOW);
    tone(PIN_BUZZER, 2000);
  } else if (alertaPreventiva) {
    if (now - lastParpadeo >= INTERVALO_PARPADEO_PREVENTIVA) {
      ledState = !ledState;
      digitalWrite(PIN_LED_VERDE, ledState ? HIGH : LOW);
      lastParpadeo = now;
    }
    digitalWrite(PIN_LED_ROJO, LOW);

    if (now - lastPitidoPreventivo >= INTERVALO_PITIDO) {
      tone(PIN_BUZZER, 1000);
      delay(DURACION_PITIDO); // pequeño bloqueo tolerable
      noTone(PIN_BUZZER);
      lastPitidoPreventivo = now;
    }
  } else {
    digitalWrite(PIN_LED_ROJO, LOW);
    digitalWrite(PIN_LED_VERDE, HIGH);
    noTone(PIN_BUZZER);
    ledState = false;
  }

  // ---- LCD ----
  actualizarLCD(alertaPreventiva, alertaEmergencia);
}

// -------------------- Funciones --------------------
void calibrarSensores() {
  long ax_sum=0, ay_sum=0, az_sum=0;
  long gx_sum=0, gy_sum=0, gz_sum=0;

  for (uint8_t i=5; i>0; i--) {
    lcd.clear();
    lcd.print("Calibrando...");
    lcd.setCursor(0,1);
    lcd.print("Segundos: "); lcd.print(i);

    long ax_tmp=0, ay_tmp=0, az_tmp=0;
    long gx_tmp=0, gy_tmp=0, gz_tmp=0;

    for (uint16_t j=0; j<200; j++) {
      mpu.getAcceleration(&ax_raw, &ay_raw, &az_raw);
      mpu.getRotation(&gx_raw, &gy_raw, &gz_raw);

      ax_tmp += ax_raw;
      ay_tmp += ay_raw;
      az_tmp += az_raw;
      gx_tmp += gx_raw;
      gy_tmp += gy_raw;
      gz_tmp += gz_raw;

      delay(5);
    }

    ax_sum += ax_tmp/200;
    ay_sum += ay_tmp/200;
    az_sum += az_tmp/200;
    gx_sum += gx_tmp/200;
    gy_sum += gy_tmp/200;
    gz_sum += gz_tmp/200;
  }

  ax_offset = ax_sum/5.0; 
  ay_offset = ay_sum/5.0;
  az_offset = (az_sum/5.0)-16384.0;
  gx_offset = gx_sum/5.0;
  gy_offset = gy_sum/5.0;
  gz_offset = gz_sum/5.0;

  lcd.clear(); lcd.print("Calibracion OK");
  delay(1000);
}

void leerMPU() {
  mpu.getAcceleration(&ax_raw, &ay_raw, &az_raw);
  mpu.getRotation(&gx_raw, &gy_raw, &gz_raw);

  float ax = (ax_raw - ax_offset)/16384.0;
  float ay = (ay_raw - ay_offset)/16384.0;
  float az = (az_raw - az_offset)/16384.0;

  float gx = (gx_raw - gx_offset)/131.0;
  float gy = (gy_raw - gy_offset)/131.0;
  float gz = (gz_raw - gz_offset)/131.0;

  angleX += gx * 0.2;
  angleY += gy * 0.2;
  angleZ += gz * 0.2;

  a_total = sqrt(ax*ax + ay*ay + az*az);
  hayMovimiento = fabs(a_total - 1.0) > UMBRAL_MOVIMIENTO_PREVENTIVO;

  bufferX[indice] = angleX;
  bufferY[indice] = angleY;
  indice = (indice+1)%LECTURAS_POR_SEG;
}

void actualizarLCD(bool alertaPreventiva, bool alertaEmergencia) {
  // Fila superior: estado de alerta
  lcd.setCursor(0,0);
  lcd.print("                "); // limpiar línea
  lcd.setCursor(0,0);

  if (alertaEmergencia) {
    String mensaje = "!!! EMERGENCIA !!!   ";
    if (millis() - lastScroll >= SCROLL_INTERVAL) {
      scrollOffset++;
      lastScroll = millis();
    }
    if (scrollOffset + LCD_WIDTH > mensaje.length()) scrollOffset = 0;
    lcd.print(mensaje.substring(scrollOffset, scrollOffset + LCD_WIDTH));
  } else if (alertaPreventiva) {
    lcd.print("Riesgo: Moderado");
    scrollOffset = 0;
  } else {
    lcd.print("Estado: Normal");
    scrollOffset = 0;
  }

  // Fila inferior: mostrar ángulos y humedad al tiempo
  lcd.setCursor(0,1);
  lcd.print("                "); // limpiar línea
  lcd.setCursor(0,1);

  // Mostrar X, Y y humedad en la misma fila
  lcd.print("X:");
  lcd.print(ultimoX);
  lcd.print((char)223); // ° símbolo
  lcd.print(" Y:");
  lcd.print(ultimoY);
  lcd.print((char)223);
  lcd.print(" H:");
  lcd.print(humedadPct);
  lcd.print("%");
}

```

Es importante aclarar que en el montaje físico se utilizó un **ESP32 Devkit V1**, lo que introduce diferencias en la configuración de pines, ya que la disposición física no coincide exactamente entre ambas versiones. Durante la simulación se mapearon los pines de acuerdo al Devkit V4, mientras que en hardware fue necesario ajustar el código para adaptarlo a los pines disponibles en el Devkit V1. Tras una investigación más profunda, se descubrió que es posible generar el simulador con la versión física DevKitV1, pero ya es un aspecto a mejorar para el futuro.

Otro aspecto importante es que **Wokwi no dispone del sensor de humedad HW-080 en su librería de componentes**, por lo que se implementó la lógica de humedad a través de un potenciómetro, simulando así las variaciones de humedad en el suelo.  

Enlace directo al simulador:  
[Proyecto Wokwi - ESP32 con MPU6050 y simulación de humedad](https://wokwi.com/projects/439547778867806209)  

Objetivos de la simulación:  
- Verificar la comunicación I2C entre el ESP32 y el MPU6050 en un entorno virtual.  
- Probar la correcta activación de LEDs y buzzer ante diferentes entradas simuladas de humedad e inclinación.  
- Confirmar la visualización de estados en el LCD de 16x2 con mensajes dinámicos.  
- Identificar errores de conexión o lógica antes de ensamblar el prototipo físico.  

Resultados esperados:  
- La simulación debía reproducir fielmente los cambios de estado (Normal, Preventivo, Emergencia).  
- Los periféricos virtuales (LEDs y buzzer) debían responder en sincronía con las condiciones programadas.  
- El LCD debía mostrar los mensajes previstos de manera clara y legible.  

Conclusión de la simulación:  
La validación previa en Wokwi permitió detectar ajustes en el mapeo de pines y en la lógica de inicialización de periféricos antes del montaje real. Este paso redujo significativamente el tiempo de depuración en hardware y aseguró una transición más confiable hacia las pruebas físicas.

---

## Configuración Experimental

Para la implementación física se utilizó un **ESP32 Devkit V1**, conectado a los siguientes elementos:

- Sensor de movimiento e inclinación MPU6050 (módulo HW-080).  
- Sensor de humedad de suelo HW-080.  
- Pantalla LCD 16x2 mediante interfaz paralela.  
- LEDs indicadores (Normal, Preventivo, Emergencia).  
- Buzzer piezoeléctrico.  

El código fue desarrollado en Arduino IDE, empleando un filtro complementario para la fusión de datos entre el acelerómetro y el giroscopio, con el fin de mejorar la estimación de los ángulos de inclinación y reducir la deriva acumulada por el giroscopio.  

Durante la calibración inicial, el sistema obtiene valores promedio en reposo para compensar los offsets de aceleración y rotación. Posteriormente, en el bucle de operación, se realizan lecturas periódicas de los sensores, que se almacenan en buffers circulares para calcular promedios y minimizar el ruido.  

Se establecieron umbrales diferenciados para condiciones preventivas y de emergencia, tanto en inclinación como en movimiento y humedad. Las señales de alerta se activan mediante la pantalla LCD, el buzzer y los LEDs de estado, diferenciando claramente entre riesgo moderado y emergencia.  

El MPU6050 (HW-080) presenta un margen de error típico en la medición del acelerómetro de aproximadamente ±0.05 g y en el giroscopio de ±0.5°/s, lo que limita la sensibilidad mínima del sistema. Por este motivo, los umbrales de inclinación y movimiento se definieron con un rango de tolerancia mayor al error esperado para evitar falsas alarmas.  

El sensor de humedad HW-080 puede presentar ruido eléctrico en condiciones de vibración o variaciones bruscas de temperatura, por lo que las lecturas deben ser filtradas y validadas con intervalos de muestreo adecuados.

---

## Resultados y Análisis

El sistema logró detectar de manera confiable condiciones anómalas de inclinación y humedad. Durante las pruebas en reposo, el error angular se mantuvo dentro de ±2°, coherente con las especificaciones del MPU6050. En presencia de movimientos bruscos, el filtro complementario permitió una recuperación rápida de la estabilidad en las lecturas, reduciendo el efecto de la deriva.  

En el caso del sensor de humedad, se obtuvo un rango de operación estable, aunque se observaron variaciones mínimas por ruido eléctrico y resolución limitada del conversor ADC del ESP32. Los umbrales de humedad se ajustaron de forma que las fluctuaciones menores no generaran falsas alertas.  

El análisis demostró que las alertas preventivas se activan de forma adecuada cuando se sobrepasan los límites de inclinación moderada o humedad intermedia, mientras que las emergencias se identifican solo cuando las condiciones exceden significativamente dichos valores. Esto confirma que la inclusión del margen de error del MPU6050 y del módulo HW-080 fue determinante para asegurar la robustez del sistema.  

En conclusión, el prototipo cumple con los objetivos de detección temprana de condiciones de riesgo, mostrando un desempeño confiable y estable en diferentes escenarios de prueba, siempre considerando las restricciones de precisión propias de los sensores empleados.

# Autoevaluación Protocolo de Pruebas

El equipo llevó a cabo un proceso de validación sistemático del sistema de monitoreo, siguiendo una metodología progresiva que inició en simulación y culminó con pruebas en hardware real. En la fase inicial se utilizaron entornos virtuales para verificar la lógica de programación, la comunicación entre dispositivos y la activación de alertas. Esta etapa permitió identificar y corregir errores de integración antes de pasar al montaje físico.

Posteriormente, en la validación experimental con el ESP32 y los sensores reales, se realizaron pruebas unitarias y de integración. El uso de un filtro complementario para combinar las lecturas del acelerómetro y el giroscopio resultó fundamental, pues permitió mejorar la estimación del ángulo de inclinación y mitigar el efecto del drift. Asimismo, se definieron umbrales diferenciados para alertas preventivas y de emergencia, lo cual otorgó mayor confiabilidad a la lógica de decisión del sistema.

No obstante, las pruebas también evidenciaron limitaciones importantes. En varios casos se detectaron falsas lecturas provocadas por vibraciones externas, como el paso de vehículos o personas cerca del montaje, que podían ser interpretadas como movimientos significativos del terreno. Esta situación resaltó la necesidad de realizar más iteraciones de prueba en condiciones variadas y de implementar técnicas adicionales de filtrado y validación cruzada entre sensores.

En conclusión, el protocolo de pruebas permitió demostrar la viabilidad del sistema y la capacidad de los sensores para generar información valiosa en escenarios de riesgo. Sin embargo, la autoevaluación del equipo reconoce que es necesario profundizar en estrategias de reducción de falsas alarmas, ya sea mediante calibraciones más finas, algoritmos de detección más robustos o el diseño de pruebas en escenarios controlados y de campo más exigentes. De este modo, el sistema podría evolucionar hacia un nivel superior de confiabilidad y aplicabilidad en contextos reales de emergencia. 

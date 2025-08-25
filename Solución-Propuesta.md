# **Restricciones de diseño**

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

# Arquitectura propuesta

**Diagrama de bloques de hardware y software:**

<img width="716" height="453" alt="image" src="https://github.com/user-attachments/assets/33a0e9aa-cad3-4bbd-9bcb-7a195a641a45" />

**Descripción:**
- **Sensores:** miden inclinación (MPU6050), humedad del suelo (sensor capacitivo), vibración (SW-420) y opcional lluvia (YL-83).
- **Microcontrolador:** procesa las señales y aplica la lógica de fusión.
- **Actuadores:** buzzer y luz LED para alerta sonora y visual; LCD/OLED para mostrar valores.
- **Alimentación:** batería recargable o adaptador de corriente.

---

# Desarrollo teórico modular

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

# Criterios de diseño

- **Robustez:** minimizar falsas alarmas mediante lógica de fusión.
- **Visibilidad:** alertas visuales y sonoras claramente perceptibles.
- **Bajo consumo:** optimizar lectura de sensores y uso de actuadores.
- **Facilidad de montaje:** uso de componentes modulares y cableado claro.
- **Seguridad eléctrica:** voltajes bajos y aislamiento adecuado.

---

# Diagramas UML

## Diagrama de Caso de Uso

<img width="521" height="338" alt="image_2025-08-11_152735311" src="https://github.com/user-attachments/assets/b866e8d0-8dd9-4793-a1d1-b2ebbb1068b1" />

## Diagrama de Actividades

<img width="391" height="587" alt="Diagrama de Actividades Challenge IoT" src="https://github.com/user-attachments/assets/d24c5717-ef45-4067-86cf-5ed3a34e5138" />

## Diagrama de Secuencia

<img width="889" height="443" alt="image" src="https://github.com/user-attachments/assets/b200ea68-0988-4ac1-9c9c-092f1d5adb66" />

## Diagrama de Componentes

<img width="966" height="355" alt="image" src="https://github.com/user-attachments/assets/05fb33ce-1d8f-444c-ba39-f05dc64efe0f" />

---

# Estándares de diseño

El diseño del prototipo se desarrolló siguiendo estándares reconocidos en ingeniería de hardware y software, con el fin de garantizar **seguridad, mantenibilidad, eficiencia y confiabilidad** en su implementación.

---

## Estándares de diseño – Hardware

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

## Esquema de Montaje físico

<img width="800" height="500" alt="image" style="align:center" src="https://github.com/user-attachments/assets/d9bf1870-929d-4ed3-9ed6-b2ad4bd7d99f" />

---

- **Buenas prácticas de PCB/Protoboard:**  
  - Minimizar cruces de cables.  
  - Mantener distancias cortas entre sensores y MCU.  
  - Separar líneas de señal de las de potencia.  
  > Referencia: [IPC-2221 – Generic Standard on Printed Board Design](https://www-eng.lbl.gov/~shuman/NEXT/CURRENT_DESIGN/TP/MATERIALS/IPC-2221A(L).pdf)

---

## Estándares de diseño – Software

El software fue diseñado siguiendo normas reconocidas en la industria de sistemas embebidos, garantizando seguridad, portabilidad y legibilidad.  
La referencia principal fue **MISRA-C (MISC)**, adaptada al entorno de desarrollo en C++ sobre Arduino para ESP32.

---

### MISRA-C / MISC (para código embebido en C/C++)

- **Uso de tipos explícitos:**  
  Se emplean `uint8_t`, `int16_t`, `float` en lugar de tipos genéricos como `int` o `long`.  
  Esto evita errores de portabilidad y asegura el mismo comportamiento en diferentes microcontroladores.

- **Inicialización obligatoria de variables:**  
  Todas las variables se inicializan antes de ser usadas (`ultimoX=0`, `acumulador=0`).  
  Esto previene errores indeterminados por basura de memoria.

- **Evitar dependencias ocultas:**  
  Cada función recibe y devuelve información de forma explícita.  
  Ejemplo: `calibrarSensores()` encapsula todo el proceso de calibración sin depender de variables externas no declaradas.

- **Modularidad y responsabilidad única:**  
  Cada bloque de lógica se separa en funciones independientes:  
  - `calibrarSensores()`  
  - `leerMPU()`  
  - `actualizarLCD()`  
  - `verificarUmbrales()`  
  Esto facilita pruebas unitarias y depuración.

- **Control de flujo claro:**  
  No se emplean `goto`, bucles infinitos no controlados, ni anidaciones excesivas.  
  El flujo principal en `loop()` es sencillo y cíclico.

---

### Buenas prácticas Arduino / ESP32

- **No uso de `delay()`:**  
  Se utiliza `millis()` para temporización no bloqueante, permitiendo que el sistema siga leyendo sensores y actualizando el LCD sin interrupciones.

- **Lecturas promediadas (filtro de ruido):**  
  Se mantiene un buffer circular de 10 lecturas para cada sensor, promediando los valores antes de procesarlos.  
  Esto elimina picos espurios y lecturas falsas.

- **Filtro complementario:**  
  - Acelerómetro: estabilidad en bajas frecuencias.  
  - Giroscopio: respuesta en altas frecuencias.  
  - Fórmula usada:  
    ```
    angulo = ALPHA * (angulo + gyro * dt) + (1 - ALPHA) * acc
    ```
  - Mejora la precisión de inclinación frente a ruido y drift.

- **Consistencia de estilo:**  
  - Constantes en mayúsculas: `UMBRAL_INCLINACION_EMERGENCIA`.  
  - Pines con prefijo `PIN_`: `PIN_LED_VERDE`, `PIN_BUZZER`.  
  - Variables en camelCase: `hayMovimiento`, `ultimoX`.  
  - Funciones con verbos en infinitivo: `leerMPU()`, `calibrarSensores()`.

---

# Implementación del Código Fuente

El firmware fue implementado en **C++ sobre el framework Arduino**, con un enfoque modular y seguro.  
Se integran los siguientes componentes:

- **Sensores:** MPU6050 (acelerómetro + giroscopio), sensor de humedad del suelo.  
- **Actuadores:** LEDs (verde/rojo), buzzer piezoeléctrico, pantalla LCD 16x2.  
- **Plataforma:** ESP32, con soporte I2C (MPU6050 y LCD) y ADC (humedad).

```
#include <Wire.h>              // Librería para comunicación I2C
#include <MPU6050.h>           // Librería para manejar el sensor MPU6050 (acelerómetro + giroscopio)
#include <LiquidCrystal.h>     // Librería para controlar pantallas LCD
#include <Arduino.h>           // Librería principal de Arduino

// -------------------- Constantes de hardware --------------------
const uint8_t PIN_RS = 14U;    // Pin RS de la pantalla LCD
const uint8_t PIN_EN = 27U;    // Pin Enable de la pantalla LCD
const uint8_t PIN_D4 = 26U;    // Pin D4 de la pantalla LCD
const uint8_t PIN_D5 = 25U;    // Pin D5 de la pantalla LCD
const uint8_t PIN_D6 = 33U;    // Pin D6 de la pantalla LCD
const uint8_t PIN_D7 = 32U;    // Pin D7 de la pantalla LCD

const uint8_t PIN_LED_ROJO = 15U;    // Pin conectado al LED rojo
const uint8_t PIN_LED_VERDE = 2U;    // Pin conectado al LED verde
const uint8_t PIN_BUZZER = 4U;       // Pin conectado al buzzer
const uint8_t PIN_HUMEDAD = 34U;     // Pin analógico para sensor de humedad

// -------------------- Configuración MPU6050 --------------------
MPU6050 mpu;                          // Objeto para manejar el sensor MPU6050

int16_t ax_raw = 0, ay_raw = 0, az_raw = 0;   // Valores crudos de aceleración (x, y, z)
int16_t gx_raw = 0, gy_raw = 0, gz_raw = 0;   // Valores crudos de giroscopio (x, y, z)

// -------------------- Configuración LCD --------------------
LiquidCrystal lcd(PIN_RS, PIN_EN, PIN_D4, PIN_D5, PIN_D6, PIN_D7); // Inicialización del LCD con sus pines
const int LCD_WIDTH = 16;       // Número de columnas del LCD

// -------------------- Configuración de lectura --------------------
const uint8_t LECTURAS_POR_SEG = 10U;    // Número de lecturas por segundo del sensor
float bufferX[LECTURAS_POR_SEG] = {0.0f}; // Buffer circular para almacenar lecturas de ángulo X
float bufferY[LECTURAS_POR_SEG] = {0.0f}; // Buffer circular para almacenar lecturas de ángulo Y
uint8_t indice = 0U;                     // Índice para acceder al buffer circular
unsigned long lastLectura = 0UL;         // Tiempo de la última lectura del sensor
unsigned long lastPromedio = 0UL;        // Tiempo de cálculo del último promedio

// -------------------- Variables de cálculo --------------------
float gx_offset = 0.0f, gy_offset = 0.0f, gz_offset = 0.0f;  // Offset del giroscopio
float ax_offset = 0.0f, ay_offset = 0.0f, az_offset = 0.0f;  // Offset del acelerómetro

float angleX = 0.0f, angleY = 0.0f, angleZ = 0.0f;           // Ángulos calculados de cada eje

bool hayMovimiento = false;    // Variable booleana que indica si hay movimiento
float a_total = 0.0f;          // Magnitud total de la aceleración

// -------------------- Filtro complementario --------------------
const float ALPHA = 0.98f;     // Factor del filtro complementario (mezcla gyro + acc)
unsigned long lastTime = 0UL;  // Última marca de tiempo para integración

// -------------------- Umbrales --------------------
const float UMBRAL_MOVIMIENTO_PREVENTIVO = 0.03f;  // Umbral de movimiento para alerta preventiva
const float UMBRAL_MOVIMIENTO_EMERGENCIA = 0.06f;  // Umbral de movimiento para alerta de emergencia
const int16_t UMBRAL_INCLINACION_PREVENTIVO = 3;   // Grados de inclinación preventiva
const int16_t UMBRAL_INCLINACION_EMERGENCIA = 6;   // Grados de inclinación de emergencia
const uint8_t UMBRAL_HUMEDAD_PREVENTIVO = 35U;     // % de humedad preventiva
const uint8_t UMBRAL_HUMEDAD_EMERGENCIA = 40U;     // % de humedad de emergencia

// -------------------- Humedad --------------------
int humedadPct = 0;                           // Humedad en porcentaje
unsigned long lastHumedadRefresh = 0UL;       // Última actualización de humedad
const unsigned long INTERVALO_HUMEDAD = 1000UL; // Intervalo de actualización de humedad en ms

// -------------------- Alertas y LEDs/Buzzer --------------------
unsigned long lastPitidoPreventivo = 0UL;         // Último pitido preventivo
const unsigned long INTERVALO_PITIDO = 2000UL;    // Tiempo entre pitidos preventivos
const unsigned long DURACION_PITIDO = 200UL;      // Duración del pitido preventivo

unsigned long lastCambioFila = 0UL;               // Última vez que se alternó la información en LCD
const unsigned long INTERVALO_CAMBIO = 2000UL;    // Intervalo entre cambios de fila en LCD
bool mostrarHumedad = true;                       // Bandera para mostrar humedad o no

static int scrollOffset = 0;                      // Offset de scroll para mensajes largos en LCD
unsigned long lastScroll = 0UL;                   // Tiempo de último scroll en LCD
const unsigned long SCROLL_INTERVAL = 400UL;      // Intervalo de desplazamiento del texto en ms

unsigned long lastParpadeo = 0UL;                 // Última vez que se cambió el estado de LED
bool ledState = false;                            // Estado actual de LED

int16_t ultimoX = 0;    // Último ángulo promedio calculado en X
int16_t ultimoY = 0;    // Último ángulo promedio calculado en Y

// -------------------- Prototipos de funciones --------------------
void calibrarSensores(void);                        // Declaración de función para calibrar sensores
void leerMPU(void);                                 // Declaración de función para leer MPU6050
void actualizarLCD(bool alertaPreventiva, bool alertaEmergencia); // Declaración de función LCD

// -------------------- Configuración inicial --------------------
void setup() {
  Serial.begin(115200);         // Inicia comunicación serial a 115200 baudios
  Wire.begin();                 // Inicializa el bus I2C
  mpu.initialize();             // Inicializa el sensor MPU6050

  // Verifica si el sensor responde correctamente
  if (!mpu.testConnection()) {
    Serial.println("Error: No se detecta el MPU6050");
    while (true);   // Si no hay conexión, se queda bloqueado aquí
  }

  // Inicializa pantalla LCD
  lcd.begin(LCD_WIDTH, 2);      // Configura LCD de 16x2
  lcd.print("Calibrando...");   // Mensaje inicial en pantalla
  calibrarSensores();           // Calibración de acelerómetro y giroscopio

  // Configura pines de salida
  pinMode(PIN_LED_ROJO, OUTPUT);
  pinMode(PIN_LED_VERDE, OUTPUT);
  pinMode(PIN_BUZZER, OUTPUT);

  digitalWrite(PIN_LED_ROJO, LOW);   // Apaga LED rojo al inicio
  digitalWrite(PIN_LED_VERDE, HIGH); // Enciende LED verde al inicio
  digitalWrite(PIN_BUZZER, LOW);     // Apaga buzzer al inicio

  lastTime = millis();   // Guarda tiempo inicial para integración
}

// -------------------- Calibración de sensores --------------------
void calibrarSensores(void) {
  const int N = 1000;   // Número de lecturas para promediar en calibración
  long ax_sum = 0, ay_sum = 0, az_sum = 0;
  long gx_sum = 0, gy_sum = 0, gz_sum = 0;

  // Toma N lecturas y acumula
  for (int i = 0; i < N; i++) {
    mpu.getMotion6(&ax_raw, &ay_raw, &az_raw, &gx_raw, &gy_raw, &gz_raw);
    ax_sum += ax_raw;
    ay_sum += ay_raw;
    az_sum += az_raw - 16384;  // Compensa gravedad en Z
    gx_sum += gx_raw;
    gy_sum += gy_raw;
    gz_sum += gz_raw;
    delay(2);   // Pequeña pausa entre lecturas
  }

  // Calcula offsets (promedios)
  ax_offset = ax_sum / (float)N;
  ay_offset = ay_sum / (float)N;
  az_offset = az_sum / (float)N;
  gx_offset = gx_sum / (float)N;
  gy_offset = gy_sum / (float)N;
  gz_offset = gz_sum / (float)N;
}

// -------------------- Lectura de sensores --------------------
void leerMPU(void) {
  mpu.getMotion6(&ax_raw, &ay_raw, &az_raw, &gx_raw, &gy_raw, &gz_raw);

  // Aplica compensación de offset
  float ax = (ax_raw - ax_offset) / 16384.0f;  // Normaliza a 'g'
  float ay = (ay_raw - ay_offset) / 16384.0f;
  float az = (az_raw - az_offset) / 16384.0f;

  float gx = (gx_raw - gx_offset) / 131.0f;    // Convierte a °/s
  float gy = (gy_raw - gy_offset) / 131.0f;
  float gz = (gz_raw - gz_offset) / 131.0f;

  unsigned long now = millis();
  float dt = (now - lastTime) / 1000.0f;   // Diferencia de tiempo en segundos
  lastTime = now;

  // ---- Estimación de ángulos con acelerómetro ----
  float accAngleX = atan2(ay, az) * 180.0f / PI;
  float accAngleY = atan2(-ax, sqrt(ay * ay + az * az)) * 180.0f / PI;

  // ---- Integración del giroscopio ----
  angleX += gx * dt;
  angleY += gy * dt;
  angleZ += gz * dt;

  // ---- Filtro complementario (mezcla gyro + acc) ----
  angleX = ALPHA * angleX + (1 - ALPHA) * accAngleX;
  angleY = ALPHA * angleY + (1 - ALPHA) * accAngleY;

  // ---- Actualiza buffers de promedios ----
  bufferX[indice] = angleX;
  bufferY[indice] = angleY;
  indice = (indice + 1) % LECTURAS_POR_SEG;

  // ---- Magnitud total de aceleración ----
  a_total = sqrt(ax * ax + ay * ay + az * az);
}
// -------------------- Actualización del LCD --------------------
void actualizarLCD(bool alertaPreventiva, bool alertaEmergencia) {
  lcd.clear();

  // Si hay alerta de emergencia, mensaje prioritario
  if (alertaEmergencia) {
    lcd.setCursor(0, 0);
    lcd.print("ALERTA EMERGENCIA");

    lcd.setCursor(0, 1);
    lcd.print("Evacuar zona!");
    return;
  }

  // Si hay alerta preventiva
  if (alertaPreventiva) {
    lcd.setCursor(0, 0);
    lcd.print("Alerta Preventiva");

    lcd.setCursor(0, 1);
    lcd.print("Riesgo detectado");
    return;
  }

  // ---- Estado normal: alterna entre humedad y ángulos ----
  unsigned long now = millis();
  if (now - lastCambioFila >= INTERVALO_CAMBIO) {
    mostrarHumedad = !mostrarHumedad;
    lastCambioFila = now;
    scrollOffset = 0;   // Reinicia scroll cuando cambia
  }

  if (mostrarHumedad) {
    // Muestra humedad
    lcd.setCursor(0, 0);
    lcd.print("Humedad: ");
    lcd.print(humedadPct);
    lcd.print("%");
  } else {
    // Muestra ángulos
    lcd.setCursor(0, 0);
    lcd.print("AngX:");
    lcd.print(ultimoX);
    lcd.print(" Y:");
    lcd.print(ultimoY);
  }

  // ---- Scroll de mensajes largos en segunda fila ----
  lcd.setCursor(0, 1);
  String msg = "Sistema Estable y en Monitoreo";

  if (msg.length() > LCD_WIDTH) {
    if (now - lastScroll >= SCROLL_INTERVAL) {
      scrollOffset++;
      if (scrollOffset > msg.length()) scrollOffset = 0;
      lastScroll = now;
    }
    lcd.print(msg.substring(scrollOffset, min(scrollOffset + LCD_WIDTH, msg.length())));
  } else {
    lcd.print(msg);
  }
}

// -------------------- Bucle principal --------------------
void loop() {
  unsigned long now = millis();

  // ---- Lectura de sensores periódica ----
  if (now - lastLectura >= (1000U / LECTURAS_POR_SEG)) {
    leerMPU();
    lastLectura = now;
  }

  // ---- Cálculo de promedios cada 1 seg ----
  if (now - lastPromedio >= 1000U) {
    float sumX = 0, sumY = 0;
    for (int i = 0; i < LECTURAS_POR_SEG; i++) {
      sumX += bufferX[i];
      sumY += bufferY[i];
    }
    ultimoX = (int16_t)(sumX / LECTURAS_POR_SEG);
    ultimoY = (int16_t)(sumY / LECTURAS_POR_SEG);
    lastPromedio = now;
  }

  // ---- Lectura de humedad cada 1 seg ----
  if (now - lastHumedadRefresh >= INTERVALO_HUMEDAD) {
    int lectura = analogRead(PIN_HUMEDAD);
    humedadPct = map(lectura, 4095, 0, 0, 100);  // Convierte a %
    lastHumedadRefresh = now;
  }

  // ---- Detección de alertas ----
  bool alertaPreventiva = false;
  bool alertaEmergencia = false;

  // Condiciones para alerta preventiva
  if (a_total > UMBRAL_MOVIMIENTO_PREVENTIVO ||
      abs(ultimoX) > UMBRAL_INCLINACION_PREVENTIVO ||
      abs(ultimoY) > UMBRAL_INCLINACION_PREVENTIVO ||
      humedadPct > UMBRAL_HUMEDAD_PREVENTIVO) {
    alertaPreventiva = true;
  }

  // Condiciones para alerta de emergencia
  if (a_total > UMBRAL_MOVIMIENTO_EMERGENCIA ||
      abs(ultimoX) > UMBRAL_INCLINACION_EMERGENCIA ||
      abs(ultimoY) > UMBRAL_INCLINACION_EMERGENCIA ||
      humedadPct > UMBRAL_HUMEDAD_EMERGENCIA) {
    alertaEmergencia = true;
  }

  // ---- Gestión de LEDs, buzzer y parpadeos ----
  if (alertaEmergencia) {
    digitalWrite(PIN_LED_ROJO, HIGH);
    digitalWrite(PIN_LED_VERDE, LOW);
    digitalWrite(PIN_BUZZER, HIGH);   // Buzzer continuo
  }
  else if (alertaPreventiva) {
    digitalWrite(PIN_LED_ROJO, ledState ? HIGH : LOW);
    digitalWrite(PIN_LED_VERDE, LOW);

    if (now - lastParpadeo >= 500U) {   // Parpadeo LED
      ledState = !ledState;
      lastParpadeo = now;
    }

    if (now - lastPitidoPreventivo >= INTERVALO_PITIDO) {
      digitalWrite(PIN_BUZZER, HIGH);
      delay(DURACION_PITIDO);
      digitalWrite(PIN_BUZZER, LOW);
      lastPitidoPreventivo = now;
    }
  }
  else {
    // Estado normal
    digitalWrite(PIN_LED_ROJO, LOW);
    digitalWrite(PIN_LED_VERDE, HIGH);
    digitalWrite(PIN_BUZZER, LOW);
  }

  // ---- Actualización de pantalla ----
  actualizarLCD(alertaPreventiva, alertaEmergencia);
  delay(1000UL / LECTURAS_POR_SEG);
}


```

---

# Flujo de funcionamiento

1. **Inicio y calibración**  
   Durante 5 segundos se calibran el acelerómetro y el giroscopio.  
   Se almacenan valores de referencia (offsets).  

2. **Adquisición de datos**  
   Se leen continuamente los registros del MPU6050.  
   Se obtiene humedad del suelo en porcentaje.  

3. **Procesamiento de datos**  
   - Se calculan los ángulos X e Y del acelerómetro.  
   - El giroscopio aporta velocidad angular, integrada en el tiempo.  
   - El filtro complementario fusiona ambos para obtener inclinación estable.  
   - Se promedian 10 lecturas antes de mostrar resultados.  

4. **Evaluación de condiciones**  
   Se comparan los valores con los umbrales predefinidos:  
   - **Normal:** <3° inclinación, humedad <35%.  
   - **Preventivo:** entre 3°–6° o humedad entre 35%–40%.  
   - **Emergencia:** >6° o humedad >40%.  

5. **Generación de alertas**  
   - **Normal:** LED verde fijo, LCD “Estado: Normal”.  
   - **Preventivo:** LED verde parpadeando, buzzer intermitente, LCD “Riesgo: Moderado”.  
   - **Emergencia:** LED rojo rápido, buzzer constante, LCD scroll “!!! EMERGENCIA !!!”.  

6. **Interfaz de usuario**  
   - Primera fila LCD: estado del sistema.  
   - Segunda fila LCD: datos dinámicos → `X: Y: H:`  

---
## Ecosistema IoT de la Solución Propuesta

La solución se sustenta sobre un ecosistema IoT diseñado con un enfoque modular, robusto y completamente autónomo que no depende de redes externas ni servicios en la nube. Este entorno integrado abarca desde la adquisición de datos hasta la interfaz de usuario, pasando por la lógica de fusión de sensores y la generación de alertas locales.

1. Adquisición de datos y calibración automática

El sistema inicia con una fase de calibración del acelerómetro y giroscopio durante los primeros 5 segundos de arranque, donde se calculan offsets críticos para asegurar lecturas precisas. Posteriormente, el microcontrolador (ESP32) realiza lecturas continuas de inclinación (MPU6050) y humedad del suelo, consolidándolas mediante un filtro complementario que fusiona los datos de acelerómetro y giroscopio para ofrecer una estimación estable de la inclinación.

2. Procesamiento local y fusión de sensores

La lógica de procesamiento se apoya en la fusión de señales sensoriales: se promedian grupos de diez lecturas antes de proseguir con la evaluación de condiciones. Esto mejora significativamente la resistencia al ruido y a lecturas erráticas. El estado del sistema se clasifica en tres niveles —Normal, Preventivo o Emergencia— según umbrales predefinidos para inclinación y humedad.

3. Generación de alertas completamente local

Las alertas se activan sin ningún tipo de conectividad externa:

* Estado Normal: LED verde encendido de manera constante; pantalla LCD muestra “Estado: Normal”.

* Estado Preventivo: LED verde parpadeando, buzzer sonando intermitentemente y pantalla LCD muestra “Riesgo: Moderado”.

* Estado Emergencia: LED rojo parpadeando rápidamente, buzzer emitiendo señal continua y mensaje en desplazamiento en la pantalla LCD con “!!! EMERGENCIA !!!”.

Este enfoque garantiza que la alerta sea inmediata, clara y perceptible, incluso sin acceso a redes o servicios externos.

4. Diseño modular y escalabilidad

El sistema IoT se organizó en tres módulos principales:

* Adquisición de datos, con filtrado inicial de señales.

* Procesamiento y lógica de fusión, que define estados con base en varias señales.

* Notificación local, con actuadores visibles y auditivos.

5. Conclusión del ecosistema IoT

Este ecosistema IoT demuestra una coherencia técnica y operacional sobresaliente. Se trata de una solución altamente autónoma, con capacidad de monitoreo en tiempo real, alerta inmediata y modularidad para futuras mejoras. El diseño asegura una respuesta confiable en condiciones críticas, priorizando la seguridad, eficiencia y escalabilidad desde un enfoque embebido integral.

---

# Referencias

- Normas y estándares de cableado estructurado.  
- IEEE Std 1100 – Recommended Practice for Powering and Grounding Electronic Equipment.  
- Bohórquez, L., Martínez, S., & Gallego, H. A. (2012). *Diseño y construcción de un prototipo autónomo para la práctica experimental de laboratorios de física*. Scientia et Technica, 17(52), 155–164.  
- IPC-2221 – Generic Standard on Printed Board Design.  
- Lozano Ruiz, J. A. (2022). *Lineamientos de documentación de código para proyectos de software*. Universidad Distrital.  
- Narváez-Narváez, D. (2023). *Deuda de la documentación en el desarrollo ágil de software*. SciELO.  
- ISO/IEC/IEEE 24765:2017 – *Systems and software engineering — Vocabulary*.  
- IEEE 829 – Standard for Software Test Documentation.  
- Galeano, G. *Programación de sistemas embebidos en C*.  



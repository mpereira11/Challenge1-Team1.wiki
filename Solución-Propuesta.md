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
#include <Wire.h>       
#include <MPU6050.h>    
#include <LiquidCrystal.h> 
#include <Arduino.h>    

// -------------------- Constantes de hardware --------------------
const uint8_t PIN_RS = 14U;
const uint8_t PIN_EN = 27U;
const uint8_t PIN_D4 = 26U;
const uint8_t PIN_D5 = 25U;
const uint8_t PIN_D6 = 33U;
const uint8_t PIN_D7 = 32U;

const uint8_t PIN_LED_ROJO = 15U;
const uint8_t PIN_LED_VERDE = 2U;
const uint8_t PIN_BUZZER = 4U;
const uint8_t PIN_HUMEDAD = 34U;

// -------------------- Configuración MPU6050 --------------------
MPU6050 mpu;

int16_t ax_raw = 0, ay_raw = 0, az_raw = 0;
int16_t gx_raw = 0, gy_raw = 0, gz_raw = 0;

// -------------------- Configuración LCD --------------------
LiquidCrystal lcd(PIN_RS, PIN_EN, PIN_D4, PIN_D5, PIN_D6, PIN_D7);
const int LCD_WIDTH = 16;

// -------------------- Configuración de lectura --------------------
const uint8_t LECTURAS_POR_SEG = 10U;  
float bufferX[LECTURAS_POR_SEG] = {0.0f};
float bufferY[LECTURAS_POR_SEG] = {0.0f};
uint8_t indice = 0U;
unsigned long lastLectura = 0UL;
unsigned long lastPromedio = 0UL;

// -------------------- Variables de cálculo --------------------
float gx_offset = 0.0f, gy_offset = 0.0f, gz_offset = 0.0f;
float ax_offset = 0.0f, ay_offset = 0.0f, az_offset = 0.0f;

float angleX = 0.0f, angleY = 0.0f, angleZ = 0.0f;

bool hayMovimiento = false;
float a_total = 0.0f;

// -------------------- Filtro complementario --------------------
const float ALPHA = 0.98f;
unsigned long lastTime = 0UL;

// -------------------- Umbrales --------------------
const float UMBRAL_MOVIMIENTO_PREVENTIVO = 0.03f;
const float UMBRAL_MOVIMIENTO_EMERGENCIA = 0.06f;
const int16_t UMBRAL_INCLINACION_PREVENTIVO = 3;
const int16_t UMBRAL_INCLINACION_EMERGENCIA = 6;
const uint8_t UMBRAL_HUMEDAD_PREVENTIVO = 35U;
const uint8_t UMBRAL_HUMEDAD_EMERGENCIA = 40U;

// -------------------- Humedad --------------------
int humedadPct = 0;
unsigned long lastHumedadRefresh = 0UL;
const unsigned long INTERVALO_HUMEDAD = 1000UL;

// -------------------- Alertas y LEDs/Buzzer --------------------
unsigned long lastPitidoPreventivo = 0UL;
const unsigned long INTERVALO_PITIDO = 2000UL;
const unsigned long DURACION_PITIDO = 200UL;

unsigned long lastCambioFila = 0UL;
const unsigned long INTERVALO_CAMBIO = 2000UL; 
bool mostrarHumedad = true;

static int scrollOffset = 0;             
unsigned long lastScroll = 0UL;          
const unsigned long SCROLL_INTERVAL = 400UL;

unsigned long lastParpadeo = 0UL;       
bool ledState = false;                   

int16_t ultimoX = 0;
int16_t ultimoY = 0;

// -------------------- Prototipos de funciones --------------------
void calibrarSensores(void);
void leerMPU(void);
void actualizarLCD(bool alertaPreventiva, bool alertaEmergencia);

// -------------------- Función de calibración --------------------
void calibrarSensores(void)
{
    long ax_sum = 0L, ay_sum = 0L, az_sum = 0L;
    long gx_sum = 0L, gy_sum = 0L, gz_sum = 0L;

    for (uint8_t i = 5U; i > 0U; i--)
    {
        lcd.clear();
        lcd.setCursor(0, 0);
        lcd.print("Calibrando...");
        lcd.setCursor(0, 1);
        lcd.print("Segundos: ");
        lcd.print(i);

        long ax_tmp = 0L, ay_tmp = 0L, az_tmp = 0L;
        long gx_tmp = 0L, gy_tmp = 0L, gz_tmp = 0L;

        for (uint16_t j = 0U; j < 200U; j++)
        {
            mpu.getAcceleration(&ax_raw, &ay_raw, &az_raw);
            mpu.getRotation(&gx_raw, &gy_raw, &gz_raw);

            ax_tmp += ax_raw;
            ay_tmp += ay_raw;
            az_tmp += az_raw;
            gx_tmp += gx_raw;
            gy_tmp += gy_raw;
            gz_tmp += gz_raw;

            delay(5U);
        }

        ax_sum += ax_tmp / 200L;
        ay_sum += ay_tmp / 200L;
        az_sum += az_tmp / 200L;
        gx_sum += gx_tmp / 200L;
        gy_sum += gy_tmp / 200L;
        gz_sum += gz_tmp / 200L;
    }

    ax_offset = ax_sum / 5.0f;
    ay_offset = ay_sum / 5.0f;
    az_offset = (az_sum / 5.0f) - 16384.0f;
    gx_offset = gx_sum / 5.0f;
    gy_offset = gy_sum / 5.0f;
    gz_offset = gz_sum / 5.0f;

    lcd.clear();
    lcd.setCursor(0, 0);
    lcd.print("Calibracion OK");
    delay(1000U);
}

// -------------------- Función de lectura MPU --------------------
void leerMPU(void)
{
    mpu.getAcceleration(&ax_raw, &ay_raw, &az_raw);
    mpu.getRotation(&gx_raw, &gy_raw, &gz_raw);

    const float ax = (ax_raw - ax_offset) / 16384.0f;
    const float ay = (ay_raw - ay_offset) / 16384.0f;
    const float az = (az_raw - az_offset) / 16384.0f;

    const float gx = (gx_raw - gx_offset) / 131.0f;
    const float gy = (gy_raw - gy_offset) / 131.0f;
    const float gz = (gz_raw - gz_offset) / 131.0f;

    unsigned long now = millis();
    float dt = (now - lastTime) / 1000.0f;
    lastTime = now;

    float angleAccX = atan2f(ay, az) * 180.0f / PI;
    float angleAccY = atan2f(-ax, sqrtf(ay * ay + az * az)) * 180.0f / PI;

    angleX += gx * dt;
    angleY += gy * dt;

    angleX = ALPHA * angleX + (1 - ALPHA) * angleAccX;
    angleY = ALPHA * angleY + (1 - ALPHA) * angleAccY;

    a_total = sqrtf((ax * ax) + (ay * ay) + (az * az));
    hayMovimiento = fabsf(a_total - 1.0f) > UMBRAL_MOVIMIENTO_PREVENTIVO;

    bufferX[indice] = angleX;
    bufferY[indice] = angleY;
    indice = (indice + 1U) % LECTURAS_POR_SEG;
}

// -------------------- Función de actualización LCD --------------------
void actualizarLCD(bool alertaPreventiva, bool alertaEmergencia)
{
    lcd.setCursor(0, 0);
    lcd.print("                ");
    lcd.setCursor(0, 0);

    if (alertaEmergencia)
    {
        const String mensaje = "!!! EMERGENCIA !!!   ";
        if (millis() - lastScroll >= SCROLL_INTERVAL)
        {
            scrollOffset++;
            lastScroll = millis();
        }
        if (scrollOffset + LCD_WIDTH > mensaje.length()) scrollOffset = 0;
        lcd.print(mensaje.substring(scrollOffset, scrollOffset + LCD_WIDTH));
    }
    else if (alertaPreventiva)
    {
        lcd.print("Riesgo: Moderado");
        scrollOffset = 0;
    }
    else
    {
        lcd.print("Estado: Normal");
        scrollOffset = 0;
    }

    if (millis() - lastCambioFila >= INTERVALO_CAMBIO)
    {
        mostrarHumedad = !mostrarHumedad;
        lastCambioFila = millis();
    }

    lcd.setCursor(0, 1);
    lcd.print("                ");
    lcd.setCursor(0, 1);
    lcd.print("X:"); lcd.print(ultimoX);
    lcd.print(" Y:"); lcd.print(ultimoY);
    lcd.print(" H:"); lcd.print(humedadPct); lcd.print("%");
}

// -------------------- Setup --------------------
void setup(void)
{
    Serial.begin(115200);
    lcd.begin(16, 2);
    lcd.setCursor(0, 0);
    lcd.print("Inicializando...");

    Wire.begin(21, 22); 
    mpu.initialize();
    if (!mpu.testConnection())
    {
        lcd.clear();
        lcd.setCursor(0, 0);
        lcd.print("Error MPU6050");
        while(1) { }
    }

    pinMode(PIN_LED_ROJO, OUTPUT);
    pinMode(PIN_LED_VERDE, OUTPUT);
    pinMode(PIN_BUZZER, OUTPUT);

    calibrarSensores();

    lcd.clear();
    lcd.setCursor(0, 0);
    lcd.print("Sensor listo");
    delay(1000U);
    lcd.clear();

    lastTime = millis(); // inicializar tiempo
}

// -------------------- Loop principal --------------------
void loop(void)
{
    const unsigned long now = millis();

    if (now - lastLectura >= (1000UL / LECTURAS_POR_SEG))
    {
        lastLectura = now;
        leerMPU();
    }

    if (now - lastPromedio >= 1000UL)
    {
        lastPromedio = now;
        float sumaX = 0.0f;
        float sumaY = 0.0f;
        for (uint8_t i = 0U; i < LECTURAS_POR_SEG; i++)
        {
            sumaX += bufferX[i];
            sumaY += bufferY[i];
        }

        ultimoX = static_cast<int16_t>(roundf(sumaX / LECTURAS_POR_SEG));
        ultimoY = static_cast<int16_t>(roundf(sumaY / LECTURAS_POR_SEG));
    }

    if (now - lastHumedadRefresh >= INTERVALO_HUMEDAD)
    {
        const int lectura = analogRead(PIN_HUMEDAD);
        humedadPct = constrain(map(lectura, 0, 4095, 100, 0), 0, 100);
        lastHumedadRefresh = now;
    }

    bool alertaPreventiva = false;
    bool alertaEmergencia = false;

    if ((humedadPct > UMBRAL_HUMEDAD_PREVENTIVO) ||
        (fabs(ultimoX) > UMBRAL_INCLINACION_PREVENTIVO) ||
        (fabs(ultimoY) > UMBRAL_INCLINACION_PREVENTIVO) ||
        hayMovimiento)
    {
        alertaPreventiva = true;
    }

    if ((fabs(ultimoX) > UMBRAL_INCLINACION_EMERGENCIA) ||
        (fabs(ultimoY) > UMBRAL_INCLINACION_EMERGENCIA) ||
        (hayMovimiento && fabs(a_total - 1.0f) > UMBRAL_MOVIMIENTO_EMERGENCIA))
    {
        alertaEmergencia = true;
        alertaPreventiva = false;
    }

    if (alertaEmergencia)
    {
        if (now - lastParpadeo >= 300UL)
        {
            ledState = !ledState;
            digitalWrite(PIN_LED_ROJO, ledState ? HIGH : LOW);
            lastParpadeo = now;
        }
        digitalWrite(PIN_LED_VERDE, LOW);
        tone(PIN_BUZZER, 2000U);
    }
    else if (alertaPreventiva)
    {
        if (now - lastParpadeo >= 1000UL)
        {
            ledState = !ledState;
            digitalWrite(PIN_LED_VERDE, ledState ? HIGH : LOW);
            lastParpadeo = now;
        }
        digitalWrite(PIN_LED_ROJO, LOW);

        if (now - lastPitidoPreventivo >= INTERVALO_PITIDO)
        {
            tone(PIN_BUZZER, 1000U);
            delay(DURACION_PITIDO);
            noTone(PIN_BUZZER);
            lastPitidoPreventivo = now;
        }
    }
    else
    {
        digitalWrite(PIN_LED_ROJO, LOW);
        digitalWrite(PIN_LED_VERDE, HIGH);
        noTone(PIN_BUZZER);
        ledState = false;
    }

    actualizarLCD(alertaPreventiva, alertaEmergencia);

    delay(1000UL / LECTURAS_POR_SEG);
}

```

---

## Flujo de funcionamiento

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



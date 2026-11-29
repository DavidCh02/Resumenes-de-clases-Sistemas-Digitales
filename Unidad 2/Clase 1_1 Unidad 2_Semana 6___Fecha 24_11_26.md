
# Clase 1 de la unidad 2 semana 6, fecha 24/11/26
**Temas:** Procesamiento Digital de Señales (DSP) y Manejo de pantallas LCD 16x2 en ESP32

---

## 1. Procesamiento Digital de Señales (DSP)

El mundo físico es analógico (señales continuas como una rampa), mientras que el microcontrolador es digital (solo entiende números discretos, como una escalera). El DSP consiste en recoger una señal analógica, convertirla en una lista de números y operar con ellos.
* **Cadena de digitalización y procesamiento:**
  1. **Sensor (ej. LM35):** Convierte una magnitud física (°C) a voltaje (mV).
  2. **ADC (Conversor Analógico-Digital):** Periférico que muestrea y cuantiza el voltaje para volverlo un número.
  3. **Código (DSP):** Escala a unidades físicas (mV a °C), limpia/filtra el ruido y toma decisiones.
  4. **Salida:** Muestra el dato (LCD) o envía una alerta.

### Muestreo
* **Muestra ($x[n]$) y Muestreo:** Una muestra es el valor de la señal en un instante específico (como una foto). El muestreo es tomar esas fotos a intervalos de tiempo fijos.
* **Periodo ($T_s$) y Frecuencia ($f_s$) de muestreo:**
  * $T_s$: Tiempo entre dos muestras (en segundos).
  * $f_s = \frac{1}{T_s}$: Cantidad de muestras por segundo (en Hz).
* **Teorema de Nyquist:** Para reconstruir una señal sin perder información, la frecuencia de muestreo debe ser mayor al doble de la frecuencia máxima de la señal:
  $$f_s > 2 \cdot f_{max}$$
* **Aliasing:** Si se muestrea demasiado lento ($f_s \le 2 \cdot f_{max}$), el ADC interpreta una señal falsa de menor frecuencia.
  * *Fórmula de frecuencia falsa:* $f_{falsa} = \vert{}f - k \cdot f_s\vert{}$ (donde $k$ es el entero que da el resultado más pequeño; ej. señal de 70 Hz muestreada a 100 Hz genera una falsa de $\vert{}70 - 100\vert{} = 30\text{ Hz}$).

### Cuantización y Resolución
* **Cuantización:** Redondear el valor de cada muestra continua al escalón numérico más cercano. La diferencia que se pierde al redondear se llama **error de cuantización** (máximo $\pm \frac{1}{2}$ escalón).
* **Resolución ($N$ bits):** Define cuántos escalones o valores posibles tiene el ADC ($2^N$).
  * **Arduino UNO (10 bits):** $2^{10} = 1024$ valores (0 a 1023).
  * **ESP32 (12 bits):** $2^{12} = 4096$ valores (0 a 4095).
* **LSB (Bit Menos Significativo):** Es el tamaño o voltaje mínimo de un solo escalón:
  $$\text{LSB} = \frac{\text{Fondo de escala (}V_{ref}\text{)}}{2^N}$$
  * *En ESP32 (a 0 dB con $V_{ref} \approx 1100\text{ mV}$):* $1100\text{ mV} \div 4096 \approx 0,27\text{ mV}$ por escalón.
* **Resolución vs. Exactitud:** La resolución es qué tan pequeño es el escalón (detalle), mientras que la exactitud es qué tan cerca está la medición del valor real.

### El ADC del ESP32, Atenuación y Ruido
* **Módulos ADC del ESP32:**
  * **ADC1 (GPIO 32 al 39):** 8 canales. Se usa para sensores (ej. GPIO34) porque **funciona incluso con el Wi-Fi encendido**.
  * **ADC2:** 10 canales, pero se bloquea/no funciona si se usa Wi-Fi.
* **Atenuación:** El ADC del ESP32 tiene una referencia interna de $\approx 1,1\text{ V}$. Para medir voltajes mayores sin quemarlo o saturarlo, usa un divisor interno (atenuación):
  * `ADC_0db`: Rango confiable de $100$ a $950\text{ mV}$ (mayor precisión/escalones más finos).
  * `ADC_2_5db`: $100$ a $1250\text{ mV}$.
  * `ADC_6db`: $150$ a $1750\text{ mV}$.
  * `ADC_11db` (por defecto): $150$ a $3100\text{ mV}$ (mayor rango, pero escalones más grandes).
  * *Regla:* Elegir siempre la atenuación más baja que cubra el voltaje máximo del sensor.
* **Calibración:** Usar `analogReadMilliVolts(pin)` en lugar de `analogRead(pin)` para obtener el voltaje ya corregido con los datos de fábrica (eFuse) del chip.
* **Ruido:** Fluctuaciones en la lectura aunque la señal física no cambie. Se combate de dos formas:
  1. **Hardware:** Colocar un condensador cerámico de $100\text{ nF}$ (código `104`) entre el pin del sensor y GND.
  2. **Software:** Promediar varias muestras seguidas (filtro de media móvil).

---

## 2. Manejo de Pantallas LCD 16x2

* **Estructura:** Tiene 16 columnas (0 a 15) y 2 filas (0 arriba, 1 abajo), dando 32 casillas en total. Cada casilla es una matriz de $5 \times 8$ puntos (la última fila suele quedar libre para el cursor).
* **Controlador HD44780:** Es el chip integrado en la pantalla que sabe dibujar los caracteres. El ESP32 no enciende punto por punto, sino que le envía el **código ASCII** de la letra (ej. `'A'` = 65) y el controlador la dibuja.
* **Memorias internas del controlador:**
  * **CGROM:** Memoria de fábrica con las formas de las letras estándar.
  * **DDRAM:** Almacena los códigos de las letras que se están mostrando actualmente en las casillas.
  * **CGRAM:** Espacio libre para crear hasta 8 caracteres personalizados (posiciones 0 a 7).

### Tipos de Conexión
1. **Conexión Directa (Paralela - 16 pines):**
   * **Alimentación:** `VSS` (GND), `VDD` (5 V) y `V0` (contraste mediante potenciómetro).
   * **Control:** `RS` (0 = comando/orden, 1 = dato/letra), `R/W` (conectado a GND para solo escribir) y `E` (*Enable*, envía el dato en su flanco de bajada).
   * **Datos:** `D0` a `D7` (en modo 4 bits solo se usan `D4-D7` enviando el byte en dos mitades para ahorrar pines).
   * **Luz de fondo:** `A` (+) y `K` (-).
   * *Desventaja:* Ocupa 6 pines GPIO del ESP32, un potenciómetro y unos 12 cables.

2. **Conexión con Módulo Adaptador I2C (PCF8574):**
   * Actúa como un "traductor" entre el ESP32 y la LCD, reduciendo la conexión a **solo 4 cables**:
     * `GND` $\rightarrow$ GND
     * `VCC` $\rightarrow$ VIN (5 V)
     * `SDA` (datos) $\rightarrow$ GPIO 21
     * `SCL` (reloj) $\rightarrow$ GPIO 22
   * Incluye un potenciómetro azul integrado para ajustar el contraste y suele usar la dirección `0x27` o `0x3F`.

### Programación Básica (`LiquidCrystal_I2C`)
* `LiquidCrystal_I2C lcd(0x27, 16, 2);` — Configura dirección, columnas y filas.
* `lcd.init();` y `lcd.backlight();` — Inicializa la pantalla y enciende la luz de fondo.

### Declaracion de IA
En el siguiente documento se declara el uso de IA para la explicación de conceptos, para la redacción de conceptos y guía de resumen en estructuración.

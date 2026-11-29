
# Clase 2, semana 6 (25/11/26) —  Ruido, Sensor LM35 y Procesamiento de Números

---

## Explicación de los Decibeles (dB)

Un **decibel (dB)** no es una unidad absoluta como los voltios o los grados, sino una forma relativa de comparar dos cantidades de la misma magnitud (como si fuera un porcentaje, pero en una **escala logarítmica**). En acústica se usa mucho para el sonido porque el oído humano percibe los cambios de intensidad de forma logarítmica, y en electrónica/ADC sirve para expresar relaciones de voltaje o atenuación ("zoom" del divisor interno) de manera compacta.

---

## Ruido  y Sensor LM35

* **Ruido:** Son fluctuaciones no deseadas que hacen que la lectura "tiemble" aunque la temperatura real no cambie. Se reduce combinando un condensador cerámico de 100 nF (`104`) entre el pin del sensor y GND (hardware) con promedios en código (software).
* **El sensor LM35:** Entrega un voltaje proporcional a la temperatura, a razón de **10 mV por cada grado Celsius** ($V = 10\,\text{mV} \times T$). Viene ajustado de fábrica (exactitud aproximada de $0,5\,^\circ\text{C}$ a $25\,^\circ\text{C}$) y para volver de milivoltios a grados se divide entre 10 ($T = \text{mV} \div 10$).
* **Conexión y rango práctico con el ESP32:**
  * Se alimenta con **5 V** (`+Vs` a `VIN`, ya que con 3,3 V —debajo de su mínimo de 4 V— da lecturas erráticas), `Vout` a un canal del `ADC1` (como `GPIO34`) y `GND` a tierra (ojo con conectarlo al revés, porque se calienta).
  * Con atenuación de **0 dB** (rango confiable de 100 a 950 mV, con referencia cercana a 1100 mV), al dividir entre 10 cubre aproximadamente de **$10\,^\circ\text{C}$ hasta $95\,^\circ\text{C}$** (en la práctica del aula/curso, alrededor de $10\,^\circ\text{C}$ a $90\,^\circ\text{C}$). En cambio, dejar `11 dB` por defecto eleva el piso confiable (~150 mV $\rightarrow$ $15\,^\circ\text{C}$), por lo que en mañanas frías por debajo de $15\,^\circ\text{C}$ leería mal.

---

## Procesamiento de los Números (DSP en Código)

1. **Escalar a unidades físicas:** Convertir los milivoltios leídos a grados Celsius dividiendo entre `10.0` (usando `float` y no división entera para no perder decimales).
2. **Filtrar con media móvil:** Promediar las últimas $N$ muestras ($y[n] = \frac{1}{N}\sum_{k=0}^{N-1} x[n-k]$) para limpiar la señal y suavizar datos atípicos o ruido. Con $N = 10$ muestras y $f_s = 10\text{ Hz}$ ($T_s = 0,1\text{ s}$), se promedia el último segundo y el tiempo de respuesta es $N \times T_s = 1\text{ s}$. Un $N$ mayor suaviza más pero vuelve más lento el sistema; un $N$ menor responde rápido pero deja pasar más ruido.
3. **Decidir con histéresis:** Usar **dos umbrales** en lugar de uno solo (por ejemplo, encender a $28\,^\circ\text{C}$ y apagar a $26\,^\circ\text{C}$) para que pequeñas oscilaciones cerca del límite no hagan que la salida (como un LED o alarma) parpadee sin parar.


### Declaracion de IA
En el siguiente documento se declara el uso de IA para la explicación de conceptos, para la redacción de conceptos y guia de resumen en estructuración.

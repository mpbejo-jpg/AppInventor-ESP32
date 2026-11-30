# Capítulo 6 – Cuaderno de trabajo

Material adicional para el Capítulo 6 de *App Inventor & ESP32* (**Termómetro con pantalla OLED y transmisión por BLE: búsqueda dinámica de servicios y características**): el capítulo de un vistazo, algunos ejercicios para hacer por tu cuenta y una tabla para resolver los problemas más comunes.

---

## El capítulo de un vistazo

| | |
|---|---|
| **Nivel** | Intermedio |
| **Tiempo estimado** | **El capítulo**: 2 horas aprox. (cableado 20 min, sketch local 30 min, sketch BLE 30 min, app 45 min)<br>**Los ejercicios de abajo**: unos 30–60 minutos cada uno |
| **Antes** | Capítulo 5 |
| **Qué necesitas** | Placa ESP32, pantalla OLED 128x64 I2C (SH1106), sensor de temperatura DS18B20, resistencia de 4.7 kΩ, pulsador, protoboard y cables, un teléfono Android |
| **Conceptos nuevos** | Bus I2C y direcciones de los dispositivos (`0x3C`) · la librería `U8g2` · OneWire, librerías `OneWire` y `DallasTemperature` · resistencia pull-up en la línea de datos · dos características: una que **notifica** al teléfono y otra en la que el teléfono **escribe** · búsqueda de servicios y características desde la app, sin UUID fijos en los bloques |
| **Al final sabrás** | mostrar datos en una pantalla, leer un sensor digital y crear una app BLE reutilizable para explorar otros dispositivos |

---

## Pruébalo tú

Tres variantes del proyecto del capítulo, de la más fácil a la más difícil. No hay instrucciones paso a paso: parte del sketch y de la app del capítulo y modifícalos. Abre las pistas solo si te atascas.

### 1. Mínima y máxima

**Objetivo**: añade a la pantalla una segunda línea con la temperatura más baja y la más alta medidas desde que se encendió el ESP32.

**Funciona si**: al calentar el sensor con los dedos sube la máxima, y los dos valores se mantienen cuando la temperatura vuelve a la normalidad.

<details>
<summary>Pista</summary>

Necesitas dos variables `float`: empieza la mínima muy alta y la máxima muy baja, así la primera lectura válida sustituye a las dos. Actualízalas solo cuando la lectura sea válida (no `DEVICE_DISCONNECTED_C`) y luego dibújalas en `updateDisplay()`.
</details>

### 2. Alarma de calor en la app

**Objetivo**: añade a la app un `TextBox` para una temperatura de alarma. Cuando la temperatura recibida sea mayor, el fondo de la pantalla se pone rojo y el teléfono vibra una vez.

**Funciona si**: poniendo la alarma un poco por encima de la temperatura de la habitación y calentando el sensor con los dedos, la pantalla se pone roja; al enfriarse, vuelve a la normalidad.

<details>
<summary>Pista</summary>

El ESP32 envía un texto como `23.5 C`. En el bloque que recibe las notificaciones divide el texto por el espacio (bloque `split` del cajón **Text**) y toma el primer elemento: es el número. Compáralo con el `TextBox`. Para la vibración usa el componente `Sound` (cajón **Media**) y su bloque `Vibrate`, y vibra solo cuando la alarma **empieza**, no en cada lectura.
</details>

### 3. Elige el intervalo de lectura *(reto)*

**Objetivo**: la temperatura se lee cada segundo. Añade al sketch una **tercera característica**, en la que el teléfono pueda escribir el intervalo en segundos (de 1 a 10), y úsala desde la app.

**Funciona si**: después de escribir `5`, la etiqueta de la app se actualiza cada 5 segundos.

<details>
<summary>Pista</summary>

Copia cómo se crea la característica de la unidad: un UUID nuevo (por ejemplo terminado en `…90ae`), la propiedad **Write** y un `onWrite` que convierta el texto en número con `toInt()` y compruebe que esté entre 1 y 10. En la app, gracias a la búsqueda dinámica, la nueva característica aparece en la lista después de **Get Services** sin cambiar ningún UUID en los bloques: solo necesitas un `TextBox`, un botón y un `WriteStrings` hacia la característica que elijas.
</details>

---

## Problemas comunes

Para problemas al cargar el sketch o con el Monitor Serie, consulta también el cuaderno del Capítulo 1.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| La pantalla se queda negra | SDA y SCL están intercambiados, o VDD no está conectado | SDA al GPIO 21, SCK/SCL al GPIO 22, VDD a 3.3V, GND a GND |
| La pantalla muestra puntos al azar o la imagen está desplazada | Tu pantalla usa otro controlador (por ejemplo SSD1306 en lugar de SH1106) | Revisa el modelo de tu pantalla y elige en el sketch el constructor `U8G2_…` correspondiente |
| El Monitor Serie muestra *"Error: sensor not responding."* | Falta la resistencia de 4.7 kΩ, o el pin de datos no está en el GPIO 4 | Pata central del DS18B20 al GPIO 4, con la resistencia de 4.7 kΩ entre esta pata y 3.3V |
| El DS18B20 se calienta pocos segundos después de encenderlo | El sensor está colocado al revés | **Quita la alimentación enseguida** y revisa: cara plana hacia ti, patas abajo, desde la izquierda: GND, DATA, 3.3V |
| La temperatura se queda en 85.0 °C | 85 °C es el valor que muestra el DS18B20 antes de su primera medida real: a menudo indica que el sensor no está bien alimentado | Comprueba que la pata derecha del DS18B20 esté a 3.3V |
| El pulsador físico no cambia la unidad | El pulsador no está entre el GPIO 25 y GND | Una pata al GPIO 25, la opuesta a GND |
| Tras Get Services la lista está vacía o es muy corta | Los servicios se leen demasiado pronto, o la conexión no ha terminado | Espera a la conexión y vuelve a pulsar Get Services |
| La etiqueta de la temperatura nunca se actualiza | En **Temperature** elegiste la característica equivocada | Temperature: la característica que termina en `…90ac`; Change: la que termina en `…90ad` |
| El botón de la unidad en la app no hace nada | No se ha elegido la característica para **Change** | Pulsa Change y elige la característica que termina en `…90ad` |

# Capítulo 17 – Cuaderno de trabajo

Material adicional para el Capítulo 17 de *App Inventor & ESP32* (**Pulsioxímetro con MAX30102: pantalla OLED, forma de onda por BLE e IA Gemini**): el capítulo de un vistazo, algunos ejercicios para hacer por tu cuenta y una tabla para resolver los problemas más comunes.

---

## El capítulo de un vistazo

| | |
|---|---|
| **Nivel** | Intermedio / Avanzado |
| **Tiempo estimado** | **El capítulo**: 3,5–4 horas aprox. (cableado 15 min, sketch local 1 hora, sketch BLE 45 min, página de la forma de onda 30 min, app con Gemini 1,5 horas)<br>**Los ejercicios de abajo**: unos 30–90 minutos cada uno |
| **Antes** | Capítulos 5–6 (BLE y pantalla OLED) |
| **Qué necesitas** | Placa ESP32, pantalla OLED 128x64 I2C (SH1106), módulo sensor MAX30102, protoboard y cables, un teléfono Android, una API key de Gemini (plan gratuito) |
| **Conceptos nuevos** | Fotopletismografía (PPG): ver el latido con la luz · cómo se estima la SpO2 con luz roja e infrarroja · la librería `SparkFun MAX3010x` y su FIFO · detección del dedo con un umbral · media móvil y descarte de valores anómalos · dos características Notify: valores y forma de onda · una página HTML/JavaScript en un `WebViewer` que dibuja un trazo de barrido · una medida de 30 segundos con cuenta atrás · una petición a Gemini con un prompt construido a partir de los datos · mantener privada una API key |
| **Al final sabrás** | leer un sensor biométrico, mostrar una señal en tiempo real en el teléfono y pedir a una inteligencia artificial generativa que comente unos datos |

> ⚠️ **No es un dispositivo médico.** El proyecto y los ejercicios tienen solo una finalidad didáctica: no uses nunca estos valores para tomar decisiones sobre la salud.

---

## Pruébalo tú

Tres variantes del proyecto del capítulo, de la más fácil a la más difícil. No hay instrucciones paso a paso: parte del sketch y de la app del capítulo y modifícalos. Abre las pistas solo si te atascas.

### 1. Valores de colores

**Objetivo**: colorea la etiqueta de la SpO2 en la app: verde del 95% hacia arriba, naranja del 90% al 94%, rojo por debajo del 90%. Añade debajo una nota breve: *"Solo con fines didácticos, no es un dispositivo médico"*.

**Funciona si**: el color de la etiqueta sigue al valor recibido, y la nota está siempre visible.

<details>
<summary>Pista</summary>

Solo hay que cambiar la app. El ESP32 envía un texto como `91,96` (pulso, SpO2): ya se divide en el bloque que actualiza las etiquetas. Después de escribir la SpO2, elige el `TextColor` con un `if … else if … else`. Cuando el valor sea `0` (sin dedo), usa un color neutro.
</details>

### 2. Un corazón que late en la pantalla

**Objetivo**: añade a la pantalla un pequeño icono de corazón que parpadee al ritmo del pulso medido.

**Funciona si**: con el dedo en el sensor, el corazón parpadea más o menos tantas veces como indica el pulso (por ejemplo 70 veces por minuto a 70 lpm), y se queda quieto sin dedo.

<details>
<summary>Pista</summary>

Dibuja un icono de 16×16 y conviértelo en números con image2cpp, como en el Capítulo 7. Del pulso obtienes el tiempo entre dos latidos: `60000 / bpm` milisegundos. Con `millis()`, enciende el corazón unos 150 ms cada vez que pase ese intervalo, y no hagas nada mientras el pulso no sea válido. Vuelve a dibujar solo la zona del icono. Si prefieres seguir los picos reales, busca los momentos en que la señal infrarroja deja de subir y empieza a bajar.
</details>

### 3. Mis medidas *(reto)*

**Objetivo**: guarda en el teléfono cada medida de 30 segundos, con fecha, pulso medio, SpO2 media, condición (en reposo o tras un esfuerzo) y el comentario de Gemini. Añade una pantalla que muestre la lista; al tocar una medida se ven sus detalles.

**Funciona si**: después de varias medidas, al cerrar y volver a abrir la app, la lista las sigue mostrando todas, la más reciente arriba.

<details>
<summary>Pista</summary>

Usa un `TinyDB` con su propio `Namespace` (mira el Capítulo 7). Puedes guardar una sola lista de medidas, en la que cada medida es a su vez una lista de valores. Al terminar una medida y tras la respuesta de Gemini, añade el nuevo elemento al principio de la lista y vuelve a guardarla. Muéstrala en un `ListView` con la fecha y las dos medias.
</details>

---

## Problemas comunes

Para problemas al cargar el sketch o con el Monitor Serie, consulta también el cuaderno del Capítulo 1.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| El Monitor Serie muestra *"Error: MAX30102 not found. Check wiring."* | El sensor no responde en el bus I2C | VIN a 3.3V, GND a GND, SCL al GPIO 22 y SDA al GPIO 21, junto con la pantalla |
| El sketch no compila: falta `MAX30105.h` | La librería de SparkFun no está instalada | Desde el Gestor de librerías instala **SparkFun MAX3010x** |
| La pantalla siempre muestra *"Place your finger"* | El dedo no cubre bien el sensor, así que el valor infrarrojo queda por debajo del umbral | Apoya suavemente la yema del dedo sobre el sensor, cubriéndolo del todo; no aprietes |
| Los valores saltan mucho o son claramente erróneos | El dedo se mueve, las manos están frías o hay esmalte de uñas | Mantén el dedo quieto, calienta las manos, evita el esmalte; espera unos segundos a la media |
| El pulso cambia "a saltos" | **El algoritmo funciona así**: con 25 lecturas por segundo el pulso solo puede tomar ciertos valores | No hace falta hacer nada; la media y el filtro de valores anómalos lo estabilizan |
| `ESP32_PulseOximeter` no aparece en el escaneo | Bluetooth o ubicación apagados, o hay otro teléfono conectado | Activa Bluetooth y ubicación, concede los permisos, desconecta el otro teléfono |
| La forma de onda no aparece en la app | El archivo `waveform.html` no está en Media, o el WebViewer no lo carga | Sube `waveform.html` a Media y revisa la dirección con la que la app lo carga |
| Ask to AI da un error | Falta la API key o es incorrecta, o se ha agotado la cuota gratuita | Pega tu clave en `geminiApiKey` en lugar de `"YourGeminiApiKey"`; si se agotó la cuota, espera y vuelve a probar más tarde |
| Ask to AI sigue desactivado | En 30 segundos no hubo ninguna lectura válida | Repite la medida manteniendo el dedo quieto |

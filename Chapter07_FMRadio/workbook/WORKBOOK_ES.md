# Capítulo 7 – Cuaderno de trabajo

Material adicional para el Capítulo 7 de *App Inventor & ESP32* (**Radio FM con TEA5767 y pantalla OLED: búsqueda de emisoras, slider y favoritas por BLE**): el capítulo de un vistazo, algunos ejercicios para hacer por tu cuenta y una tabla para resolver los problemas más comunes.

---

## El capítulo de un vistazo

| | |
|---|---|
| **Nivel** | Intermedio |
| **Tiempo estimado** | **El capítulo**: 2,5–3 horas aprox. (cableado 20 min, sketch local 40 min, sketch BLE 40 min, app 1 hora)<br>**Los ejercicios de abajo**: unos 45–60 minutos cada uno |
| **Antes** | Capítulos 5 y 6 |
| **Qué necesitas** | Placa ESP32, pantalla OLED 128x64 I2C (SH1106), módulo de radio FM TEA5767, tres pulsadores, condensador cerámico de 100 nF (recomendado), auriculares, protoboard y cables, un teléfono Android |
| **Conceptos nuevos** | Dos dispositivos en el mismo bus I2C (`0x3C` y `0x60`) · hablar con un módulo directamente con `Wire`, sin una librería específica · frecuencia, nivel de señal, silencio · un icono bitmap creado con image2cpp · tres características BLE: frecuencia (notify), sintonía directa y comandos (write) · `TinyDB` y su `Namespace` · `Notifier` · imágenes usadas como botones |
| **Al final sabrás** | controlar un módulo registro a registro, repartir el trabajo de un dispositivo en varios canales BLE y guardar datos de forma permanente en el teléfono |

---

## Pruébalo tú

Tres variantes del proyecto del capítulo, de la más fácil a la más difícil. No hay instrucciones paso a paso: parte del sketch y de la app del capítulo y modifícalos. Abre las pistas solo si te atascas.

### 1. ¿Es una favorita?

**Objetivo**: cuando la radio está sintonizada en una emisora que ya has guardado, la app muestra su nombre (por ejemplo "★ Radio Uno") junto a la frecuencia.

**Funciona si**: al sintonizar una frecuencia guardada, con los botones o con el slider, aparece el nombre; en cualquier otra frecuencia desaparece.

<details>
<summary>Pista</summary>

Solo hay que cambiar la app. En el bloque que recibe la frecuencia, recorre las emisoras guardadas en `TinyDB` y compara su frecuencia con la recibida. Compáralas como números, o como texto con el mismo número de decimales: `100.3` y `100.30` no son el mismo texto.
</details>

### 2. La radio recuerda la última emisora

**Objetivo**: cuando apagas y vuelves a encender el ESP32, la radio arranca en la última emisora que estabas escuchando, en lugar de la frecuencia inicial del sketch.

**Funciona si**: después de sintonizar una emisora, al apagar y volver a encender, la pantalla muestra la misma frecuencia.

<details>
<summary>Pista</summary>

Usa la librería `Preferences` (el Capítulo 11 la explica en detalle): guarda la frecuencia cada vez que cambie y léela en `setup()` antes del primer `tuneTo()`. Si todavía no se ha guardado nada, usa la frecuencia inicial. Para no desgastar la memoria, guarda solo cuando la frecuencia lleve unos segundos sin cambiar.
</details>

### 3. Las barras de señal en la app *(reto)*

**Objetivo**: la pantalla ya muestra la intensidad de la señal (de 0 a 15). Muestra la misma información en la app, por ejemplo como barra o como número.

**Funciona si**: al sintonizar una emisora fuerte y una débil, la barra de la app cambia como la de la pantalla.

<details>
<summary>Pista</summary>

El sketch ya lee `signalLevel`. Puedes añadirlo al texto que envía la característica de la frecuencia (por ejemplo `100.3;12`), o crear una característica nueva con **Notify**. En la app divide el texto por el `;` y usa el número para el ancho de un arrangement o para una etiqueta. Si cambias el formato del texto de la frecuencia, actualiza todos los bloques que lo leen.
</details>

---

## Problemas comunes

Para problemas al cargar el sketch o con el Monitor Serie, consulta también el cuaderno del Capítulo 1.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| La pantalla funciona, pero la radio no responde | El TEA5767 no está alimentado a 5V, o en tu módulo los pines están en otro orden | VDD del TEA5767 a 5V, SDA al GPIO 21, SCL al GPIO 22; revisa las serigrafías de tu módulo |
| La pantalla dejó de funcionar al añadir la radio | Un cable del bus compartido está mal | Los dos módulos comparten SDA (GPIO 21) y SCL (GPIO 22): revisa de nuevo cada conexión |
| Solo se oye ruido y la búsqueda no encuentra emisoras | Falta la antena o es demasiado corta | Conecta la antena y extiéndela; prueba cerca de una ventana |
| Se oyen siseos o chasquidos | El ruido eléctrico del ESP32 llega al módulo de radio | Revisa primero la antena y luego añade el condensador de 100 nF lo más cerca posible de VCC y GND del TEA5767 |
| No hay sonido, pero la frecuencia cambia | El silencio está activado, o los auriculares no están bien conectados | Pulsa el botón de silencio (GPIO 27) y revisa la conexión de los auriculares |
| Tras la conexión la app no muestra ninguna frecuencia | **La app funciona así**: la frecuencia solo llega cuando cambia | Pulsa un botón de la protoboard o de la app: a partir de ahí la frecuencia se actualiza sola |
| El slider solo sintoniza al levantar el dedo | **La app funciona así**: envía la frecuencia al terminar el movimiento | Arrastra el slider y suéltalo en la frecuencia que quieras |
| Ves emisoras guardadas que nunca guardaste | Con el Companion los proyectos comparten el mismo espacio de `TinyDB` | Pon a la propiedad `Namespace` de `TinyDB` un nombre único, por ejemplo `FMRadioBLE` |
| `ESP32-Radio` no aparece en el escaneo | Bluetooth o ubicación apagados, o hay otro teléfono conectado | Activa Bluetooth y ubicación, concede los permisos, desconecta el otro teléfono |

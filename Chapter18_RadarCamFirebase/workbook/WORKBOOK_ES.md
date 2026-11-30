# Capítulo 18 – Cuaderno de trabajo

Material adicional para el Capítulo 18 de *App Inventor & ESP32* (**Cámara con sensor de movimiento y Firebase (ESP32-S3)**): el capítulo de un vistazo, algunos ejercicios para hacer por tu cuenta y una tabla para resolver los problemas más comunes.

---

## El capítulo de un vistazo

| | |
|---|---|
| **Nivel** | Avanzado |
| **Tiempo estimado** | **El capítulo**: 5–6 horas aprox. (Firebase Storage y plan Blaze 45 min, cableado 15 min, sketch 2 horas, app con dos Screens 2 horas, pruebas 30 min)<br>**Los ejercicios de abajo**: unos 30–120 minutos cada uno |
| **Antes** | Capítulo 16 (Firebase, autenticación, `FirebaseManager`) y Capítulo 12 (configuración desde la app) |
| **Qué necesitas** | Placa Freenove ESP32-S3 WROOM con cámara, sensor PIR HC-SR501, pulsador, protoboard y cables, un teléfono Android, el proyecto de Firebase del Capítulo 16 con Storage activado |
| **Conceptos nuevos** | El ESP32-S3 y su PSRAM · la cámara integrada, el tamaño de las fotos y el reloj XCLK · el sensor de movimiento PIR y sus ajustes · Firebase Storage, el plan Blaze y su umbral gratuito · las reglas de Storage para usuarios autenticados · inicio de sesión desde el sketch (email/password) y renovación del token · subir una foto y guardar el evento con su token en el Realtime Database · un LED RGB integrado (WS2812) usado como piloto de estado · una app con dos Screens de verdad |
| **Al final sabrás** | hacer fotos con un ESP32, guardarlas en la nube de forma protegida y encontrarlas por fecha desde una app |

> ⚠️ **Privacidad**: la cámara fotografía a personas. Úsala solo donde tengas derecho a hacerlo, y avisa a quien viva o pase por ese lugar.

---

## Pruébalo tú

Tres variantes del proyecto del capítulo, de la más fácil a la más difícil. No hay instrucciones paso a paso: parte del sketch y de la app del capítulo y modifícalos. Abre las pistas solo si te atascas.

### 1. Hoy, con un toque

**Objetivo**: en la pantalla Photos añade un botón **Today** que ponga From y To en la fecha de hoy y lance la búsqueda enseguida. Junto a los resultados muestra cuántos eventos se han encontrado.

**Funciona si**: al pulsar Today, la lista muestra los eventos de hoy y la etiqueta su número.

<details>
<summary>Pista</summary>

Solo hay que cambiar la app. El componente `Clock` te da la fecha de hoy: dale el mismo formato que a las fechas elegidas con los selectores de fecha, y llama al mismo procedimiento que usa el botón **Search**. El número de eventos es la `length of list` de los resultados.
</details>

### 2. Luz para la foto

**Objetivo**: a oscuras las fotos salen negras. Usa el LED RGB de la placa como una pequeña luz blanca, encendida solo mientras se hace la foto.

**Funciona si**: en una habitación a oscuras, poniendo la mano delante de la cámara, la foto la muestra, al menos de cerca.

<details>
<summary>Pista</summary>

El LED es un WS2812 controlado con `Adafruit_NeoPixel`, el mismo que se usa para el estado. Justo antes de la captura ponlo en blanco total con `setPixelColor()` y `show()`, espera un momento para que la cámara ajuste la exposición, haz la foto y devuelve al LED su color de estado normal. La luz es débil: solo funciona con objetos cercanos a la cámara.
</details>

### 3. Un aviso en la app *(reto)*

**Objetivo**: mientras la app está abierta, una foto nueva no debe esperar a una búsqueda: el teléfono vibra y muestra *"Motion detected"* en cuanto se guarda un evento nuevo en la base de datos.

**Funciona si**: con la app abierta en la pantalla principal, al pasar delante del sensor el teléfono vibra en pocos segundos y aparece el mensaje.

<details>
<summary>Pista</summary>

La extensión `FirebaseManager` puede escuchar en tiempo real los cambios de la base de datos, con `StartListening` y el evento `GotRealtimeUpdate`. Empieza a escuchar en la ruta de los eventos de hoy tras el inicio de sesión, y deja de escuchar al salir de la pantalla. En el evento usa el componente `Sound` para vibrar y un `Notifier` para el mensaje.
</details>

---

## Problemas comunes

Para problemas al cargar el sketch o con el Monitor Serie, consulta también el cuaderno del Capítulo 1.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| La cámara no arranca, o el sketch se reinicia en la primera foto | La PSRAM no está activada, o está seleccionada la placa equivocada | **Herramientas → Placa → ESP32S3 Dev Module** y **Herramientas → PSRAM → OPI PSRAM** |
| La placa se desconecta del Wi-Fi o el router la rechaza | El reloj de la cámara interfiere con la radio Wi-Fi de esta placa | Deja `xclk_freq_hz` en 6 MHz, como en el sketch; recuérdalo también si partes del ejemplo CameraWebServer |
| El PIR detecta movimiento siempre | El PIR está alimentado a 3.3V y su salida se queda en HIGH | Alimenta el VCC del PIR a **5V**; la salida OUT sigue a 3,3V y va directamente al GPIO 1 |
| Ninguna foto durante el primer minuto tras encenderlo | **El sketch funciona así**: el PIR necesita alrededor de un minuto para estabilizarse | Espera un minuto antes de probar |
| Demasiadas fotos del mismo paso | El tiempo mínimo entre fotos es demasiado corto, o el PIR mantiene la salida activa mucho tiempo | Aumenta el tiempo entre dos fotos en Parameters; baja el trimmer de tiempo del PIR |
| La subida de las fotos falla | Storage no está activado, o no se ha publicado la regla de Storage | Activa Storage con el plan Blaze y publica `allow read, write: if request.auth != null;` |
| La subida y el inicio de sesión fallan aunque el Wi-Fi funciona | Las credenciales enviadas a la placa no son las de una cuenta confirmada | Inicia sesión en la app con una cuenta confirmada antes de enviar los ajustes: la app envía a la placa las mismas credenciales |
| La búsqueda no encuentra eventos | No hay fotos en las fechas elegidas, o has iniciado sesión con otra cuenta | Elige la fecha de hoy después de pasar delante del sensor, y usa la misma cuenta que la placa |
| La pantalla Parameters no guarda | El teléfono no está en la misma red que la placa | Vuelve a conectar el teléfono a la red de casa; la IP de la placa se lee de Firebase |
| El LED parpadea despacio en ámbar | La placa no tiene ajustes Wi-Fi | Conéctate a `RadarCam-Setup` y envía los ajustes desde la app; para empezar de cero, mantén pulsado el botón (GPIO 42) 3 segundos |

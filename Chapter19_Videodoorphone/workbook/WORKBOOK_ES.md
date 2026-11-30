# Capítulo 19 – Cuaderno de trabajo

Material adicional para el Capítulo 19 de *App Inventor & ESP32* (**Videoportero: ESP32-S3, WebSocket en Render y notificaciones Pushy**): el capítulo de un vistazo, algunos ejercicios para hacer por tu cuenta y una tabla para resolver los problemas más comunes.

---

## El capítulo de un vistazo

| | |
|---|---|
| **Nivel** | Avanzado |
| **Tiempo estimado** | **El capítulo**: 6–8 horas aprox., mejor repartidas en varias sesiones (Pushy 20 min, relay en GitHub y Render 1 hora, cableado 30 min, sketch 2 horas, app con tres extensiones 2 horas, pruebas 1 hora)<br>**Los ejercicios de abajo**: unos 30–120 minutos cada uno |
| **Antes** | Capítulo 18 (ESP32-S3 con cámara) y Capítulo 12 (configuración desde la app) |
| **Qué necesitas** | Placa Freenove ESP32-S3 WROOM con cámara, micrófono I2S INMP441, amplificador I2S MAX98357A con altavoz de 4 Ω, módulo de relé de 1 canal, LED verde con resistencia de 220 Ω, pulsador, protoboard y cables, un teléfono Android, cuentas gratuitas en Pushy, GitHub y Render |
| **Conceptos nuevos** | El NAT, y por qué hace falta un relay con dirección pública · WebSocket: una conexión que queda abierta en ambos sentidos · mensajes de texto (JSON) y mensajes binarios con un byte de tipo · un stream MJPEG mostrado en un `WebViewer` · audio digital en el bus I2S: micrófono y amplificador · un pequeño servidor Node.js publicado en Render desde un repositorio de GitHub · variables de entorno para las claves secretas · notificaciones push con Pushy y los topics · las extensiones `PushyMe`, `WebSocketExt` y `AudioStream` |
| **Al final sabrás** | transmitir vídeo y audio en ambos sentidos entre un ESP32 y un teléfono en cualquier parte del mundo, y despertar una app con una notificación push |

> ⚠️ **Privacidad y seguridad**: el videoportero graba imágenes y voces de quien llama a la puerta: avisa a las personas y respeta las normas de tu país. El relé controla una carga de baja tensión; no lo conectes a una cerradura real alimentada por la red sin la ayuda de alguien con experiencia.

---

## Pruébalo tú

Tres variantes del proyecto del capítulo, de la más fácil a la más difícil. No hay instrucciones paso a paso: parte del sketch, del relay y de la app del capítulo y modifícalos. Abre las pistas solo si te atascas.

### 1. ¿Cuánto dura la llamada?

**Objetivo**: durante una llamada, la app muestra cuánto tiempo lleva en curso, en minutos y segundos.

**Funciona si**: al responder una llamada, el contador empieza en 00:00 y aumenta cada segundo; al cerrar la llamada se detiene.

<details>
<summary>Pista</summary>

Solo hay que cambiar la app. Usa un `Clock` con un intervalo de 1000 ms: ponlo en marcha en `WebSocketExt1.Connected`, donde la app responde a la llamada, y detenlo cuando se cierre la llamada. En cada tic, suma uno a un contador y muéstralo dividido en minutos y segundos (`quotient` y `modulo` del cajón **Math**).
</details>

### 2. El registro de llamadas

**Objetivo**: añade al relay una página `/calls` que muestre en el navegador las 10 últimas llamadas, con fecha, hora y si alguien respondió.

**Funciona si**: después de llamar unas cuantas veces, al abrir en un navegador `https://<tu servicio>.onrender.com/calls` aparece la lista.

<details>
<summary>Pista</summary>

Todo ocurre en `server.js`. Guarda un array de llamadas: añade un elemento cuando llegue `call_request` y márcalo como respondido cuando responda la app. En el servidor HTTP, además de `/mjpeg`, responde a `/calls` con una pequeña página HTML construida a partir del array. Sube el cambio a GitHub: Render lo publica solo. Recuerda que en el plan gratuito la lista se pierde cuando el servicio se duerme.
</details>

### 3. ¿Quién llamó mientras no estaba? *(reto)*

**Objetivo**: por cada llamada que nadie responde, el relay guarda una foto del visitante, y la página `/calls` la muestra junto a la llamada.

**Funciona si**: al llamar sin responder, después de 60 segundos la página `/calls` muestra la llamada como perdida, con una foto de quien estaba en la puerta.

<details>
<summary>Pista</summary>

El relay ya recibe cada fotograma de vídeo del ESP32 (los mensajes binarios que empiezan por `0x01`). Durante una llamada, guarda en memoria el último fotograma. Cuando pasen los 60 segundos sin respuesta, cópialo en el elemento de esa llamada. Para mostrarlo en la página puedes convertirlo en texto con `buffer.toString('base64')` y ponerlo en un `<img src="data:image/jpeg;base64,…">`. Guarda solo unas pocas fotos, para no llenar la memoria del plan gratuito.
</details>

---

## Problemas comunes

Para problemas al cargar el sketch o con el Monitor Serie, consulta también el cuaderno del Capítulo 1.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| La dirección del servicio no muestra *"videodoorphone relay ok"* | La publicación en Render ha fallado, o el servicio se está despertando | Abre los **Logs** en Render; en el plan gratuito la primera petición tras una pausa puede tardar: espera y recarga |
| La primera llamada tras una pausa larga llega con retraso | **El plan gratuito de Render funciona así**: el servicio se duerme cuando no se usa | No hace falta hacer nada; las llamadas siguientes son rápidas |
| La placa no se conecta al relay | La dirección se escribió con `https://`, o es incorrecta | En Render URL escribe solo la dirección, por ejemplo `mirelay.onrender.com`, sin `https://` |
| La notificación no llega | El nombre del paquete en Pushy, la clave secreta o el topic no coinciden, o la app no tiene permiso para notificaciones | Revisa el nombre del paquete (`appinventor.ai_…`), las variables `PUSHY_API_KEY` y `PUSHY_TOPIC` en Render, y permite las notificaciones de la app |
| El sketch no compila | Faltan librerías, o la PSRAM no está activada | Instala **ArduinoJson** y **WebSockets**; elige **ESP32S3 Dev Module** y **OPI PSRAM** |
| El vídeo funciona pero no oyes nada de la puerta | El micrófono no está en el canal o en los pines previstos | INMP441: SCK al GPIO 14, WS al GPIO 1, SD al GPIO 21, L/R a GND, VDD a 3.3V |
| Quien está en la puerta no te oye | La app no tiene permiso de micrófono, o el amplificador no tiene alimentación | Permite el micrófono; MAX98357A: Vin a 5V, BCLK al GPIO 39, LRC al GPIO 38, DIN al GPIO 47 |
| Un pitido fuerte o eco | El altavoz está demasiado cerca del micrófono | Aleja el altavoz del micrófono, u oriéntalos en direcciones distintas |
| La llamada se cierra sola | **El relay funciona así**: sin respuesta, la llamada termina a los 60 segundos | Responde antes de 60 segundos |
| Open Door no hace nada | El módulo de relé está configurado para el nivel de activación contrario, o la señal no está en el GPIO 42 | Revisa el jumper High/Low del módulo y el cable del GPIO 42 |

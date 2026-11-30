# Capítulo 15 – Cuaderno de trabajo

Material adicional para el Capítulo 15 de *App Inventor & ESP32* (**Control de acceso RFID por MQTT**): el capítulo de un vistazo, algunos ejercicios para hacer por tu cuenta y una tabla para resolver los problemas más comunes.

---

## El capítulo de un vistazo

| | |
|---|---|
| **Nivel** | Avanzado |
| **Tiempo estimado** | **El capítulo**: 3,5–4 horas aprox. (instancia de CloudAMQP 20 min, cableado 30 min, sketch 1,5 horas, app con dos extensiones y APK 1 hora)<br>**Los ejercicios de abajo**: unos 30–90 minutos cada uno |
| **Antes** | Capítulo 12 (configuración Wi-Fi desde la app y `Preferences`) |
| **Qué necesitas** | Placa ESP32, lector RFID RC522, etiquetas MIFARE Classic, módulo de relé de 1 canal, LED RGB (o tres LED) con tres resistencias, pulsador, protoboard y cables, un teléfono Android **con NFC**, una cuenta gratuita de CloudAMQP |
| **Conceptos nuevos** | RFID, etiquetas pasivas y UID de las etiquetas MIFARE Classic · el lector RC522 en el bus SPI y la librería `MFRC522` · una lista blanca guardada en `Preferences`, una clave por UID · MQTT: broker, topics, publish y subscribe · un broker MQTT gratuito en la nube (CloudAMQP) con TLS en el puerto 8883 · la librería `PubSubClient` · lectura del UID con el NFC del teléfono (extensión `MifareInfo`) · crear e instalar un APK |
| **Al final sabrás** | reconocer tarjetas RFID, gestionar una lista de accesos desde cualquier sitio y hacer que una app y una placa hablen a través de un broker MQTT en Internet |

> ⚠️ **Seguridad**: en los ejercicios el relé controla un LED o una carga de baja tensión. No lo conectes a una cerradura eléctrica real alimentada por la red sin la ayuda de alguien con experiencia en instalaciones eléctricas.

---

## Pruébalo tú

Tres variantes del proyecto del capítulo, de la más fácil a la más difícil. No hay instrucciones paso a paso: parte del sketch y de la app del capítulo y modifícalos. Abre las pistas solo si te atascas.

### 1. El registro de confirmaciones

**Objetivo**: la app recibe las confirmaciones del ESP32 en `home/badge/status` (`ADDED:…`, `REMOVED:…`). Muéstralas en una lista, con la hora a la que llegaron, la más reciente arriba.

**Funciona si**: después de añadir y quitar algunas tarjetas, la lista muestra cada operación con su hora.

<details>
<summary>Pista</summary>

Solo hay que cambiar la app. En el bloque que recibe los mensajes MQTT, cuando el topic sea `home/badge/status`, añade un elemento al principio de una lista global (`insert list item` en el índice 1) con la hora del componente `Clock` y el texto del mensaje. Muestra la lista en un `ListView`.
</details>

### 2. Abre la puerta desde la app

**Objetivo**: añade a la app un botón **Open**. Abre la puerta (relé durante 3 segundos, LED verde) incluso sin tarjeta, desde cualquier sitio.

**Funciona si**: al pulsar Open, incluso con el teléfono en datos móviles, el relé conmuta 3 segundos y el LED se pone verde.

<details>
<summary>Pista</summary>

Elige un topic nuevo, por ejemplo `home/door/open`. En el sketch suscríbete a él en el mismo sitio donde te suscribes a los topics de las tarjetas, y cuando llegue un mensaje llama a la misma función que se ejecuta con una tarjeta válida. En la app el botón publica cualquier texto en ese topic. Confirma la apertura en `home/badge/status`, para que aparezca también en el registro del ejercicio 1.
</details>

### 3. Registro de accesos y alta rápida *(reto)*

**Objetivo**: cada vez que se lee una tarjeta, el ESP32 comunica a la app si el acceso se ha concedido o denegado. En la app, al tocar una tarjeta denegada en la lista, su UID se copia en la pantalla Tag, lista para añadirla con **Add**.

**Funciona si**: al acercar al lector una tarjeta desconocida, aparece en la app como denegada; al tocarla y pulsar Add, la próxima vez esa tarjeta abre la puerta.

<details>
<summary>Pista</summary>

En `pollRfid()` ya tienes el UID y el resultado de `isBadgeValid()`: publícalos en un topic nuevo, por ejemplo `home/badge/access`, como `GRANTED:A35F1208` o `DENIED:A35F1208`. En la app divide el mensaje por los `:` (bloque `split`), guarda los eventos en una lista y, en `AfterPicking` del `ListView`, copia el UID en el campo `tbTag`.
</details>

---

## Problemas comunes

Para problemas al cargar el sketch o con el Monitor Serie, consulta también el cuaderno del Capítulo 1.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| El lector no lee ninguna tarjeta | El RC522 está alimentado a 5V, o un cable SPI está mal | Alimentación a **3.3V**; RST al GPIO 22, SDA (CS) al GPIO 21, SCK al GPIO 18, MISO al GPIO 19, MOSI al GPIO 23 |
| El LED azul sigue parpadeando | La placa no está conectada al Wi-Fi | Revisa el nombre y la contraseña de la red de casa; si están mal, mantén pulsado el botón de reset (GPIO 33) 5 segundos y repite la configuración con `RFID_Setup` |
| El Wi-Fi funciona, pero MQTT no se conecta | Host, puerto, usuario o contraseña no coinciden con los datos de CloudAMQP | Cópialos exactamente de **MQTT details**, con el puerto 8883 |
| La app no lee el UID de la tarjeta | La extensión `MifareInfo` no funciona en el Companion, o el NFC está apagado | Crea el APK e instálalo; activa el NFC en los ajustes del teléfono; acerca la tarjeta a la parte trasera del teléfono |
| Una tarjeta añadida desde la app sigue siendo rechazada | El UID escrito en la app es distinto del que ve el lector | Compáralo con el Monitor Serie (*"Badge detected: …"*): el ESP32 usa letras hexadecimales mayúsculas sin espacios, por ejemplo `A35F1208` |
| La app no recibe las confirmaciones | La app no está conectada al broker, o no está suscrita a `home/badge/status` | Comprueba que la app se conecte tras guardar los datos MQTT y se suscriba al topic de estado |
| El encendido y el apagado del relé están invertidos | Tu módulo de relé se activa con el nivel contrario | Intercambia en el sketch los niveles que se escriben en el pin del relé |
| Los ajustes no llegan a la placa | El teléfono no está conectado a la red `RFID_Setup` | Conéctate a `RFID_Setup`, confirma "mantener conexión" y pulsa Save en la app |

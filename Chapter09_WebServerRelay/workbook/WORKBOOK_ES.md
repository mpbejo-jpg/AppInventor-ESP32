# Capítulo 9 – Cuaderno de trabajo

Material adicional para el Capítulo 9 de *App Inventor & ESP32* (**El relé controlado por Wi-Fi: el ESP32 se convierte en servidor web**): el capítulo de un vistazo, algunos ejercicios para hacer por tu cuenta y una tabla para resolver los problemas más comunes.

---

## El capítulo de un vistazo

| | |
|---|---|
| **Nivel** | Intermedio |
| **Tiempo estimado** | **El capítulo**: 1,5 horas aprox. (cableado 15 min, sketch 30 min, app 40 min)<br>**Los ejercicios de abajo**: unos 20–60 minutos cada uno |
| **Antes** | Capítulo 6 (pantalla OLED) |
| **Qué necesitas** | Placa ESP32, módulo de relé de 1 canal de 5V, pantalla OLED 128x64 I2C (SH1106), protoboard y cables, un teléfono Android |
| **Conceptos nuevos** | Wi-Fi en modo punto de acceso (`softAP`) y la dirección fija `192.168.4.1` · un servidor web en el ESP32 (`WebServer`, `server.on`) · peticiones GET con parámetros (`/relay?state=ON`) · códigos de respuesta HTTP (200, 400) · el relé y los dos lados del módulo · el componente `Web` de App Inventor, `Get` y `GotText` |
| **Al final sabrás** | convertir el ESP32 en un pequeño servidor web y controlarlo por Wi-Fi desde una app o desde cualquier navegador |

> ⚠️ **Seguridad**: haz estos ejercicios solo con cargas de baja tensión (un LED, un pequeño ventilador a pilas). El lado del relé con los bornes de tornillo nunca debe conectarse a la red eléctrica (230V) si no tienes experiencia con instalaciones eléctricas.

---

## Pruébalo tú

Tres variantes del proyecto del capítulo, de la más fácil a la más difícil. No hay instrucciones paso a paso: parte del sketch y de la app del capítulo y modifícalos. Abre las pistas solo si te atascas.

### 1. Sin la app

**Objetivo**: controla el relé usando solo el navegador del teléfono, sin la app de App Inventor.

**Funciona si**: al escribir la dirección correcta en el navegador, el relé conmuta y la página muestra la respuesta del ESP32.

<details>
<summary>Pista</summary>

La app no hace nada más que un navegador: visita una dirección. Conecta el teléfono a la red `ESP32_Relay` y abre en el navegador `http://192.168.4.1/relay?state=ON`. Luego prueba `state=OFF`, un valor incorrecto y la dirección `/ping`: fíjate en lo que responde el ESP32 cada vez.
</details>

### 2. La app conoce el estado real

**Objetivo**: al abrirse, la app no sabe si el relé está encendido o apagado. Añade al sketch una dirección `/status` y úsala en la app para mostrar el estado real nada más arrancar.

**Funciona si**: al encender el relé, cerrar la app y volver a abrirla, la app muestra que el relé está encendido.

<details>
<summary>Pista</summary>

En el sketch añade un `server.on("/status", …)` con una función que lea el pin del relé con `digitalRead()` y responda `ON` u `OFF`. En la app llama a `Web1.Get` sobre `/status` en `Screen1.Initialize`. Como `GotText` recibe todas las respuestas, mira la `url` para distinguir esta petición de las demás.
</details>

### 3. Interruptor temporizado *(reto)*

**Objetivo**: añade un parámetro a la petición, por ejemplo `/relay?state=ON&minutes=5`: el relé se enciende y se apaga solo después de los minutos elegidos. La pantalla muestra cuánto tiempo falta.

**Funciona si**: después de una petición con `minutes=1`, el relé se apaga solo al cabo de un minuto y la pantalla hace la cuenta atrás.

<details>
<summary>Pista</summary>

`server.hasArg("minutes")` te dice si el parámetro está, y `server.arg("minutes").toInt()` te da el valor. Guarda el momento en que el relé debe apagarse (`millis()` más los minutos en milisegundos) y compruébalo en `loop()`. No uses `delay()`: el servidor web tiene que seguir respondiendo. Una petición OFF normal debe cancelar el temporizador.
</details>

---

## Problemas comunes

Para problemas al cargar el sketch o con el Monitor Serie, consulta también el cuaderno del Capítulo 1.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| La red `ESP32_Relay` no aparece en el teléfono | El sketch no ha arrancado, o el teléfono busca solo redes de 5 GHz | Comprueba en el Monitor Serie que el punto de acceso ha arrancado; el ESP32 solo funciona a 2,4 GHz |
| El teléfono se conecta a la red y luego la abandona solo | La red no tiene acceso a Internet y Android pasa a los datos móviles | Confirma "mantener conexión" cuando Android te avise; si hace falta, desactiva los datos móviles durante la prueba |
| La app muestra un error y no pasa nada | El teléfono no está en la red del ESP32, o la dirección IP es incorrecta | Conéctate a `ESP32_Relay` (contraseña `Relay_123`) y comprueba que la casilla contenga `192.168.4.1` |
| El Notifier muestra el código 400 | La petición no está bien escrita: falta el parámetro `state`, o su valor no es exactamente `ON` u `OFF` | Revisa cómo se construye la dirección en los bloques: `/relay?state=ON` o `/relay?state=OFF`, en mayúsculas |
| El relé no conmuta | VCC no está a 5V, o IN no está en el GPIO 26 | VCC al pin V5, GND a GND, IN al GPIO 26 |
| ON apaga el relé y OFF lo enciende | Tu módulo de relé se activa con nivel LOW, mientras que el sketch espera un módulo activo en HIGH | Intercambia `HIGH` y `LOW` en `handleRelay()` y en `setup()` |
| El relé conmuta, pero la carga no se enciende | La carga está en los bornes equivocados | Usa COM y NO para encender cuando el relé está activo; NC funciona al revés |
| La pantalla se queda negra | Las mismas causas que en el Capítulo 6 | SDA al GPIO 21, SCK al GPIO 22, VDD a 3.3V, GND a GND |

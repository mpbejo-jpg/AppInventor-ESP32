# Capítulo 11 – Cuaderno de trabajo

Material adicional para el Capítulo 11 de *App Inventor & ESP32* (**Reloj con el tiempo: ESP32, ILI9341, DS3231 y OpenWeatherMap**): el capítulo de un vistazo, algunos ejercicios para hacer por tu cuenta y una tabla para resolver los problemas más comunes.

---

## El capítulo de un vistazo

| | |
|---|---|
| **Nivel** | Intermedio |
| **Tiempo estimado** | **El capítulo**: 3–3,5 horas aprox. (cuenta de OpenWeatherMap 10 min, cableado 20 min, sketch 1,5 horas, app con extensión 1 hora)<br>**Los ejercicios de abajo**: unos 30–90 minutos cada uno |
| **Antes** | Capítulo 10 (misma pantalla, mismo `User_Setup.h` y mismos valores de calibración) |
| **Qué necesitas** | Placa ESP32, pantalla táctil ILI9341, módulo RTC DS3231 con pila CR1220, pulsador, protoboard y cables, un teléfono Android, una cuenta gratuita de OpenWeatherMap |
| **Conceptos nuevos** | Punto de acceso para la primera configuración y luego estación en la red de casa · ajustes guardados en la memoria permanente del ESP32 (`Preferences`) · el reloj RTC DS3231 y `lostPower()` · el bus I2C trasladado a pines libres (`Wire.begin(32, 33)`) · llamadas HTTPS a una API web y lectura de la respuesta JSON · un icono del tiempo a partir de un código · pulsación larga para borrar los ajustes · la extensión `OpenWeatherMapExt` |
| **Al final sabrás** | crear un dispositivo que se configura desde una app, recuerda sus ajustes, mantiene la hora y obtiene datos de Internet |

---

## Pruébalo tú

Tres variantes del proyecto del capítulo, de la más fácil a la más difícil. No hay instrucciones paso a paso: parte del sketch y de la app del capítulo y modifícalos. Abre las pistas solo si te atascas.

### 1. El día de la semana

**Objetivo**: añade a la pantalla del reloj el nombre del día (lunes, martes…).

**Funciona si**: la pantalla muestra el día correcto, y cambia a medianoche.

<details>
<summary>Pista</summary>

La hora leída del DS3231 es un objeto `DateTime`, que tiene `dayOfTheWeek()`: devuelve un número de 0 (domingo) a 6 (sábado). Prepara un array con los siete nombres y usa el número como índice. Dibuja el texto en el mismo sitio donde se dibuja la fecha, borrando antes el anterior.
</details>

### 2. Presentación automática

**Objetivo**: la pantalla pasa del reloj al tiempo solo cuando la tocas. Haz que cambie sola cada 10 segundos, sin que el toque deje de funcionar.

**Funciona si**: sin tocar nada, la pantalla alterna reloj y tiempo cada 10 segundos; un toque cambia de pantalla al instante.

<details>
<summary>Pista</summary>

Recuerda cuándo cambió la pantalla por última vez (`millis()`). En `loop()`, si han pasado más de 10 segundos, llama al mismo código que usa el toque para cambiar de pantalla y actualiza el tiempo. Hazlo solo si el tiempo está configurado, como hace el toque.
</details>

### 3. La hora llega de Internet *(reto)*

**Objetivo**: en el capítulo la fecha y la hora las envía la app. Como el ESP32 está conectado a Internet, haz que ajuste el DS3231 por sí solo, tomando la hora exacta de un servidor de hora (NTP).

**Funciona si**: después de borrar los ajustes y configurar de nuevo el Wi-Fi, el reloj muestra la hora correcta sin usar la pantalla Clock de la app.

<details>
<summary>Pista</summary>

`configTzTime()` (incluida en el paquete de placas ESP32) se conecta a un servidor NTP y gestiona también la zona horaria y el horario de verano, por ejemplo con `"CET-1CEST,M3.5.0,M10.5.0/3"` para Italia y España. Una vez conectado, `getLocalTime()` rellena una estructura `tm`: úsala para construir un `DateTime` y escríbelo en el DS3231 con `rtc.adjust()`. Hazlo una vez tras la conexión y luego, por ejemplo, una vez al día.
</details>

---

## Problemas comunes

Para problemas al cargar el sketch o con el Monitor Serie, consulta también el cuaderno del Capítulo 1.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| El tiempo no llega durante la primera hora | La nueva API key de OpenWeatherMap todavía no está activa | **No es un error del código**: tras el registro puede tardar hasta una hora; espera y vuelve a probar |
| La "Min" de hoy parece demasiado alta | Las previsiones empiezan ahora: las horas más frías del día pueden haber pasado ya | **No es un error de cálculo**, es un límite de la API |
| Tras apagarlo la hora es incorrecta y arranca de una fecha provisional | Falta la pila CR1220 del DS3231 o está agotada | Pon una pila CR1220 nueva y envía otra vez la fecha y la hora desde la app |
| El RTC no responde | El DS3231 está en los pines I2C por defecto, que aquí están ocupados | SDA del DS3231 al GPIO 32, SCL al GPIO 33 |
| El táctil reacciona en el sitio equivocado | Los valores de calibración no son los de tu pantalla | Copia en `touchCalibration` los mismos cinco números que usaste en el Capítulo 10 |
| La app no consigue enviar los ajustes Wi-Fi | El teléfono no está conectado a la red del ESP32 | Conéctate a `ESP32_ArtClock_Setup` (contraseña `12345678`) y confirma "mantener conexión" |
| La app no consigue enviar fecha, hora o tiempo | El teléfono no está en la misma red de casa que el ESP32, o la dirección IP es incorrecta | Vuelve a conectar el teléfono a la red de casa y usa la IP que aparece arriba a la derecha en la pantalla |
| Al tocar la pantalla no aparece el tiempo | El tiempo aún no se ha configurado | Envía ciudad y unidades desde la pantalla Weather de la app |
| Tras cambiar de router el reloj ya no se conecta | Siguen guardadas las credenciales Wi-Fi antiguas | Mantén pulsado el botón de reset (GPIO 27) 3 segundos y repite la primera configuración |

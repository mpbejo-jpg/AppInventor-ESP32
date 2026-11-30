# Capítulo 14 – Cuaderno de trabajo

Material adicional para el Capítulo 14 de *App Inventor & ESP32* (**Domótica con ESP-NOW: termostato y sensor de ventana**): el capítulo de un vistazo, algunos ejercicios para hacer por tu cuenta y una tabla para resolver los problemas más comunes.

---

## El capítulo de un vistazo

| | |
|---|---|
| **Nivel** | Avanzado |
| **Tiempo estimado** | **El capítulo**: 4–5 horas aprox. (cableado de las dos placas 45 min, sketch del termostato 1,5 horas, sketch del sensor de ventana 45 min, emparejamiento y pruebas 30 min, app 1 hora)<br>**Los ejercicios de abajo**: unos 30–120 minutos cada uno |
| **Antes** | Capítulo 6 (DS18B20), Capítulos 10–11 (pantalla táctil) y Capítulo 12 (configuración Wi-Fi desde la app) |
| **Qué necesitas** | Dos placas ESP32, pantalla táctil ILI9341, sonda DS18B20, resistencia de 4.7 kΩ, módulo de 4 relés, contacto reed con imán, LED con resistencia de 220–330 Ω, tres pulsadores, protoboard y cables, un teléfono Android |
| **Conceptos nuevos** | ESP-NOW: dos placas que hablan sin router · broadcast y unicast · el canal Wi-Fi y por qué el sensor debe encontrarlo · emparejamiento automático guardado con `Preferences` · Deep Sleep y despertar por un pin (`ext0`) en un GPIO compatible con RTC · contacto reed · etapas del ventilador con histéresis · Wi-Fi y ESP-NOW en la misma placa · un servidor web con el estado en JSON y un POST para las credenciales |
| **Al final sabrás** | hacer que dos placas ESP32 trabajen juntas sin red, crear un sensor a pilas que duerme, y controlar un sistema de calefacción/refrigeración desde una pantalla táctil y una app |

> ⚠️ **Seguridad**: los relés controlan un ventilador y una válvula. Durante los ejercicios conecta solo cargas de baja tensión (LED, pequeños ventiladores a pilas), nunca la red eléctrica.

---

## Pruébalo tú

Tres variantes del proyecto del capítulo, de la más fácil a la más difícil. No hay instrucciones paso a paso: parte de los sketches y de la app del capítulo y modifícalos. Abre las pistas solo si te atascas.

### 1. Confort y Eco

**Objetivo**: añade a la app dos botones: **Comfort** pone 21 °C y **Eco** pone 18 °C, con un solo toque.

**Funciona si**: al pulsar Comfort o Eco, la temperatura de consigna de la pantalla cambia al momento a 21 o 18 °C.

<details>
<summary>Pista</summary>

Solo hay que cambiar la app. El termostato ya tiene `/settemp?value=22.5`: los dos botones llaman a la misma dirección que usan + y −, con un valor fijo. Como todas las respuestas llegan a `Web1.GotText` con el mismo JSON, la pantalla se actualiza sola.
</details>

### 2. ¿Cuánto tiempo lleva abierta la ventana?

**Objetivo**: cuando la ventana está abierta, la pantalla muestra no solo *WINDOW OPEN* sino también cuántos minutos lleva abierta.

**Funciona si**: al abrir la ventana y esperar, el número de minutos de la pantalla aumenta; al cerrarla, el mensaje desaparece.

<details>
<summary>Pista</summary>

En el termostato, guarda `millis()` en el momento en que llega por ESP-NOW el mensaje "ventana abierta". Mientras la ventana siga abierta, recalcula los minutos una vez por segundo y vuelve a dibujar solo esa parte de la pantalla, para evitar parpadeos.
</details>

### 3. Dos ventanas *(reto)*

**Objetivo**: el termostato acepta un único sensor de ventana. Haz que acepte dos (o más) y bloquee el sistema si **al menos una** ventana está abierta.

**Funciona si**: al abrir cualquiera de las dos ventanas el termostato se bloquea; solo vuelve a funcionar cuando las dos están cerradas.

<details>
<summary>Pista</summary>

El termostato tiene que recordar cada sensor por separado: la función de recepción de ESP-NOW recibe la dirección MAC del remitente, así que puedes guardar un array con las direcciones MAC y el estado de cada ventana. `windowOpen` pasa a ser "al menos una abierta". El Capítulo 16 muestra cómo el termostato gestiona varios nodos emparejados: míralo antes de empezar.
</details>

---

## Problemas comunes

Para problemas al cargar el sketch o con el Monitor Serie, consulta también el cuaderno del Capítulo 1.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| El LED del sensor de ventana parpadea 3 veces en cada envío | El sensor no llega al termostato, a menudo porque el router ha cambiado de canal Wi-Fi | Repite el emparejamiento: abre el modo de emparejamiento en el termostato y mantén pulsado el reset del sensor mientras pulsas su EN/RESET |
| El sensor prueba todos los canales y luego desiste | El modo de emparejamiento no estaba activo en el termostato | Pulsa el botón de emparejamiento del termostato (*PAIRING MODE ACTIVE*) **antes** de encender o resetear el sensor |
| La ventana aparece siempre abierta | El imán está demasiado lejos del contacto reed, o el reed no está entre el GPIO 33 y GND | Acerca el imán al contacto reed y revisa los dos cables |
| El sensor de ventana nunca se despierta | El contacto reed se movió a un pin que no puede despertar el ESP32 del Deep Sleep | Usa el GPIO 33, u otro pin compatible con RTC (0, 2, 4, 12–15, 25–27, 32–39) |
| El termostato no se conecta al Wi-Fi al primer intento | Algunas placas fallan el primer intento tras encenderse | **Es lo esperado**: el sketch vuelve a intentarlo solo; espera unos segundos |
| La app no se conecta al termostato | La dirección IP es incorrecta, o el teléfono no está en la red de casa | Usa la dirección IP que aparece en la pantalla tras la configuración, con el teléfono en la misma red |
| Los relés siguen apagados aunque la habitación esté lejos de la consigna | La ventana está abierta, la diferencia es menor de 0,5 °C, o la estación es incorrecta | Cierra la ventana; revisa verano/invierno: en verano el termostato enfría, en invierno calienta |
| Falta la temperatura o es incorrecta | La DS18B20 no tiene la resistencia pull-up, o no está en el GPIO 26 | DATA al GPIO 26, con la resistencia de 4.7 kΩ hacia 3.3V |
| La pantalla o el táctil no funcionan bien | `User_Setup.h` o los valores de calibración no son los de tu pantalla | Usa el mismo `User_Setup.h` y los mismos valores de calibración del Capítulo 10 |

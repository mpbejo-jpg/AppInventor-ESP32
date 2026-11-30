# Capítulo 16 – Cuaderno de trabajo

Material adicional para el Capítulo 16 de *App Inventor & ESP32* (**Domótica: RFID, MQTT y Firebase Realtime Database**): el capítulo de un vistazo, algunos ejercicios para hacer por tu cuenta y una tabla para resolver los problemas más comunes.

---

## El capítulo de un vistazo

| | |
|---|---|
| **Nivel** | Avanzado |
| **Tiempo estimado** | **El capítulo**: 6–8 horas aprox., mejor repartidas en varias sesiones (proyecto de Firebase 30 min, cableado de los tres nodos 1 hora, tres sketches 3 horas, app 2 horas, emparejamiento y pruebas 1 hora)<br>**Los ejercicios de abajo**: unos 45–120 minutos cada uno |
| **Antes** | Capítulos 14 y 15 |
| **Qué necesitas** | Tres placas ESP32, el material del Capítulo 14 (termostato y sensor de ventana) y del Capítulo 15 (nodo RFID), un teléfono Android con NFC, una cuenta gratuita de Firebase y la instancia de CloudAMQP del Capítulo 15 |
| **Conceptos nuevos** | Un sistema de tres nodos con un nodo central · un único formato de mensaje ESP-NOW para todos los nodos, con un tipo de mensaje · una sola ventana de emparejamiento para varios nodos, y una pulsación larga para borrarlos · reenvío de comandos de MQTT a ESP-NOW · Firebase Realtime Database: un árbol JSON, reglas basadas en `$uid`, autenticación Email/password · la extensión `FirebaseManager` · una sola Screen con muchos arrangements y una variable `Position` |
| **Al final sabrás** | diseñar un pequeño sistema domótico en el que cada nodo tiene su tarea, y guardar los datos compartidos en una base de datos en la nube protegida con inicio de sesión |

> ⚠️ **Seguridad**: como en los Capítulos 14 y 15, en los ejercicios los relés controlan solo cargas de baja tensión.

---

## Pruébalo tú

Tres variantes del proyecto del capítulo, de la más fácil a la más difícil. No hay instrucciones paso a paso: parte de los sketches y de la app del capítulo y modifícalos. Abre las pistas solo si te atascas.

### 1. Busca una tarjeta

**Objetivo**: con muchas tarjetas la lista se hace larga. Añade un `TextBox` encima de la lista: mientras escribes, la lista muestra solo las tarjetas cuyo nombre contiene el texto escrito.

**Funciona si**: al escribir algunas letras de un nombre quedan solo las tarjetas que coinciden; al vaciar la casilla vuelven todas.

<details>
<summary>Pista</summary>

Solo hay que cambiar la app. Guarda en una variable global la lista completa descargada de Firebase y construye una segunda lista con solo los elementos cuyo nombre `contains` el texto (pasa ambos a minúsculas con `downcase`). Muestra la segunda lista en el `ListView` y usa el evento `TextChanged` del `TextBox`. Al tocar un elemento, recuerda que su posición se refiere a la lista filtrada.
</details>

### 2. Tarjetas con caducidad

**Objetivo**: al añadir una tarjeta también puedes darle una fecha de caducidad (por ejemplo para un invitado). En la lista, las tarjetas caducadas aparecen en rojo y la app propone borrarlas.

**Funciona si**: al añadir una tarjeta con la fecha de ayer, aparece en rojo en la lista, y al confirmar el borrado desaparece de Firebase y del nodo RFID.

<details>
<summary>Pista</summary>

Firebase no tiene un esquema fijo: junto al nombre de la tarjeta puedes guardar un campo nuevo, por ejemplo `expires`, como texto `yyyy/MM/dd`. En la app usa un `DatePicker` para elegirla y compárala con la fecha de hoy mediante el componente `Clock`. Para borrar, reutiliza el procedimiento del botón **Delete**, que quita la tarjeta de Firebase y envía el comando por MQTT.
</details>

### 3. ¿Quién ha entrado? *(reto)*

**Objetivo**: cada vez que se acerca una tarjeta al lector, la app muestra quién era (el nombre guardado en Firebase) y si se concedió el acceso, también cuando estás fuera de casa.

**Funciona si**: al acercar una tarjeta al lector, en pocos segundos la app muestra el nombre de la tarjeta y el resultado.

<details>
<summary>Pista</summary>

El nodo RFID no habla con MQTT: solo habla con el termostato. Añade un nuevo tipo de mensaje (por ejemplo `MSG_BADGE_ACCESS = 6`) que el nodo RFID envíe al termostato tras cada lectura, con el UID y el resultado. El termostato lo publica en un topic nuevo, por ejemplo `home/badge/access`. En la app busca el UID en la lista descargada de Firebase para encontrar el nombre. Recuerda actualizar el formato del mensaje en **los tres** sketches.
</details>

---

## Problemas comunes

Para problemas al cargar el sketch o con el Monitor Serie, consulta también el cuaderno del Capítulo 1. Para el sensor de ventana y el termostato, consulta también el cuaderno del Capítulo 14.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| Sign In falla incluso con la contraseña correcta | No se ha confirmado la dirección de correo, o Email/password no está activado | Abre el enlace recibido por correo; en Firebase, **Authentication → Método de acceso**, activa Email/password |
| La app no puede leer ni escribir las tarjetas | No se ha publicado la regla basada en `$uid`, o `databaseURL` y `apiKey` son incorrectos | Publica la regla en la pestaña **Rules** y vuelve a copiar los dos valores de los ajustes de la app web |
| El nodo RFID no se empareja: su LED azul no parpadea 4 veces | La ventana de emparejamiento del termostato está cerrada | Pulsa el botón de emparejamiento del termostato (*PAIRING MODE ACTIVE*) y luego pulsa brevemente el botón del nodo RFID |
| Se añade una tarjeta en la app pero el nodo RFID la sigue rechazando | El nodo RFID no está emparejado, o el termostato no está conectado al broker | Revisa el emparejamiento; comprueba en el Monitor Serie del termostato que MQTT esté conectado y que llegue el comando |
| El estado del termostato no aparece en la app | Los datos MQTT no se enviaron al termostato, o la app no está conectada al broker | Repite la configuración desde la red `Thermostat_Setup` con broker, puerto 8883, usuario y contraseña |
| Tras una pulsación larga en el botón de emparejamiento, el sensor de ventana y el nodo RFID dejan de funcionar | **El termostato funciona así**: 5 segundos en el botón de emparejamiento borran todos los nodos emparejados | Vuelve a emparejar los dos nodos, como en la primera configuración |
| La app no lee el UID con NFC | La extensión no funciona en el Companion, o el NFC está apagado | Crea el APK e instálalo, y activa el NFC |
| El nodo RFID ha perdido el emparejamiento pero no quieres perder las tarjetas | — | Mantén pulsado el botón del nodo RFID 5 segundos: borra solo el emparejamiento, no la lista de tarjetas |

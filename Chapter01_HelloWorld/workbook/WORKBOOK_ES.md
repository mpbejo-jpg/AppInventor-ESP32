# Capítulo 1 – Cuaderno de trabajo

Material adicional para el Capítulo 1 de *App Inventor & ESP32* (**Mi primer proyecto: LED, pulsador y control desde el teléfono**): el capítulo de un vistazo, algunos ejercicios para hacer por tu cuenta y una tabla para resolver los problemas más comunes.

---

## El capítulo de un vistazo

| | |
|---|---|
| **Nivel** | Principiante |
| **Tiempo estimado** | **El capítulo**: 1–1,5 horas aprox. (cableado 15 min, sketch local 15 min, sketch Bluetooth y app 45 min)<br>**Los ejercicios de abajo**: unos 30 minutos cada uno |
| **Antes** | Capítulo 0: Arduino IDE con el paquete de placas ESP32, una cuenta de App Inventor y la app Companion en el teléfono |
| **Qué necesitas** | Placa ESP32, LED rojo, resistencia de 220 Ω, pulsador, protoboard y cables, un teléfono Android |
| **Conceptos nuevos** | GPIO como entrada y salida · `INPUT_PULLUP` · `digitalRead` / `digitalWrite` · Monitor Serie · Bluetooth Classic (`BluetoothSerial`) · emparejar un dispositivo · `ListPicker`, `BluetoothClient`, `SendText` · el bloque `if…then…else` · el operador OR (`\|\|`) |
| **Al final sabrás** | leer un pulsador, controlar un LED y manejar el ESP32 desde una app hecha por ti |

---

## Pruébalo tú

Tres variantes del proyecto del capítulo, de la más fácil a la más difícil. No hay instrucciones paso a paso: parte del sketch y de la app del capítulo y modifícalos. Abre las pistas solo si te atascas.

### 1. Un pulsador que conmuta

**Objetivo**: en la Parte 1 el LED solo queda encendido mientras mantienes pulsado el botón. Cambia el sketch para que **cada pulsación cambie el estado del LED**: pulsas una vez y se enciende, pulsas otra vez y se apaga.

**Funciona si**: el LED se queda en el nuevo estado al soltar el pulsador, y cada pulsación cambia el estado una sola vez.

<details>
<summary>Pista</summary>

Necesitas una variable que recuerde el estado del LED y una forma de detectar el **momento** en que el pulsador pasa de suelto (`HIGH`) a pulsado (`LOW`), no solo que está pulsado. Guarda la lectura anterior en otra variable y compárala con la nueva.

Si a veces una pulsación cambia el estado dos veces, los contactos del pulsador "rebotan": una pausa breve después de cada pulsación detectada lo soluciona.
</details>

### 2. Un tercer comando: parpadeo

**Objetivo**: añade a la app un botón **Blink**. Al pulsarlo, el LED empieza a parpadear (medio segundo encendido, medio segundo apagado) y sigue hasta que pulses **On** u **Off**.

**Funciona si**: el LED parpadea después de Blink, queda encendido fijo después de On, se apaga después de Off, y el pulsador físico funciona en todo momento.

<details>
<summary>Pista</summary>

En la app, el nuevo botón envía un carácter nuevo, por ejemplo `"2"`. En el sketch el comando ya no es solo encendido/apagado: en lugar de un `bool` conviene una variable con tres valores posibles (apagado, encendido, parpadeo).

Para que el LED parpadee sin bloquear el resto del loop, no uses un `delay()` largo: usa `millis()` para comprobar cuánto tiempo ha pasado desde el último cambio.
</details>

### 3. El ESP32 responde a la app *(reto)*

**Objetivo**: hasta ahora el teléfono habla y el ESP32 escucha. Ahora haz que el ESP32 también hable: al pulsar el **pulsador físico**, la etiqueta de la app muestra `"Button pressed"`, y al soltarlo `"Button released"`.

**Funciona si**: la etiqueta cambia en una fracción de segundo al pulsar y soltar el pulsador de la protoboard.

<details>
<summary>Pista</summary>

En el ESP32, `SerialBT.println()` envía un texto al teléfono. Envía el mensaje solo cuando el estado del pulsador **cambia**, no en cada vuelta del loop, o llenarás la app de mensajes.

En la app, el teléfono tiene que comprobar cada cierto tiempo si ha llegado algo: necesitas un componente `Clock`, `BluetoothClient1.BytesAvailableToReceive` y `ReceiveText`. Es justo lo que explica el Capítulo 2: este reto es un buen anticipo.
</details>

---

## Problemas comunes

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| La carga falla con *"Failed to connect to ESP32"* | La placa no entra en modo de carga, el cable USB es solo de carga o el puerto es incorrecto | Mantén pulsado el botón **BOOT** mientras el IDE muestra *Connecting…*; prueba otro cable USB; revisa **Herramientas → Puerto** |
| El Monitor Serie muestra símbolos extraños | La velocidad del Monitor Serie no coincide con la del sketch | Pon el Monitor Serie a **115200 baudios** |
| El LED no se enciende nunca | LED colocado al revés o falta la conexión a GND | La pata larga (ánodo) va hacia el GPIO 4 a través de la resistencia, la corta (cátodo) a GND; revisa primero el cable de GND |
| El LED está siempre encendido, incluso sin pulsar (Parte 1) | Los dos cables del pulsador están en patas del mismo par interno, así que el circuito está siempre cerrado | Usa dos patas del pulsador **diagonalmente opuestas** |
| Al pulsar no pasa nada y el Monitor Serie siempre muestra `1` | El pulsador no está conectado al GPIO 5 o a GND | Comprueba que una pata vaya al GPIO 5 y la opuesta a GND |
| El Sketch 2 no compila: *"Bluetooth is not enabled!"* | Está seleccionada una placa sin Bluetooth Classic (por ejemplo ESP32-S3) | Selecciona **ESP32 Dev Module** en **Herramientas → Placa** |
| `ESP32_HelloWorld` no aparece en la lista de la app | El dispositivo no se ha emparejado o el Bluetooth del teléfono está apagado | Empareja primero `ESP32_HelloWorld` en los ajustes Bluetooth del teléfono y luego abre la app |
| El dispositivo aparece, pero la etiqueta muestra *"Disconnected!"* | Está cargado el Sketch 1 en lugar del 2, el ESP32 no tiene alimentación o ya hay otro teléfono conectado | Carga el Sketch 2, revisa la alimentación, desconecta el otro teléfono |
| *"Connected!"*, pero On y Off no hacen nada | La app envía caracteres distintos de los que espera el sketch | Los botones deben enviar exactamente `"1"` y `"0"`; mira el Monitor Serie: ahí se imprime cada carácter recibido |
| Después de On, el pulsador físico ya no apaga el LED | **No es una avería**: el LED se enciende si el pulsador está pulsado **o** si la app lo ha pedido | Pulsa **Off** en la app; a partir de ahí el pulsador funciona como en la Parte 1 |

# Capítulo 5 – Cuaderno de trabajo

Material adicional para el Capítulo 5 de *App Inventor & ESP32* (**Control de un servomotor: mando local y control por BLE con giroscopio**): el capítulo de un vistazo, algunos ejercicios para hacer por tu cuenta y una tabla para resolver los problemas más comunes.

---

## El capítulo de un vistazo

| | |
|---|---|
| **Nivel** | Principiante / Intermedio |
| **Tiempo estimado** | **El capítulo**: 1,5–2 horas aprox. (cableado 15 min, sketch local 20 min, sketch BLE 30 min, app con extensión 45 min)<br>**Los ejercicios de abajo**: unos 30–60 minutos cada uno |
| **Antes** | Capítulos 1–4 |
| **Qué necesitas** | Placa ESP32, microservo SG90, dos pulsadores, protoboard y cables, un teléfono Android con acelerómetro |
| **Conceptos nuevos** | Servomotor y librería `ESP32Servo` · `millis()` para moverse en pasos pequeños · Bluetooth Low Energy: servidor, servicio, característica, UUID · el advertising y por qué hay que reiniciarlo tras una desconexión · las extensiones de App Inventor (`.aix`) · la extensión `BluetoothLE` y `WriteStrings` · el acelerómetro y la "zona muerta" |
| **Al final sabrás** | llevar un servo a un ángulo preciso, crear un dispositivo BLE en el ESP32 y enviarle los valores de un sensor del teléfono |

---

## Pruébalo tú

Tres variantes del proyecto del capítulo, de la más fácil a la más difícil. No hay instrucciones paso a paso: parte del sketch y de la app del capítulo y modifícalos. Abre las pistas solo si te atascas.

### 1. Bloquea la posición

**Objetivo**: añade a la app un interruptor **Hold**. Cuando está activo, el servo se queda donde está aunque inclines el teléfono; cuando está apagado, vuelve a seguir al teléfono.

**Funciona si**: con Hold activo puedes inclinar el teléfono como quieras y el servo no se mueve.

<details>
<summary>Pista</summary>

Solo hay que cambiar la app. El valor lo envía el bloque `Clock1.Timer`, cada 100 ms. Cuando cambie el interruptor, apaga o vuelve a encender la propiedad `TimerEnabled` del Clock. Cuidado con no encenderlo mientras la app está desconectada.
</details>

### 2. Deslizador o inclinación

**Objetivo**: añade un `Slider` de -90 a 90 y un interruptor que elija la fuente: el acelerómetro, como en el capítulo, o el deslizador.

**Funciona si**: en modo deslizador el servo sigue al slider e ignora la inclinación del teléfono; en modo inclinación funciona como antes.

<details>
<summary>Pista</summary>

El sketch no hay que tocarlo: ya acepta valores de -90 a 90. En la app, dentro de `Clock1.Timer`, elige qué valor enviar con un `if` que mire el interruptor. El resto del bloque (redondeo, `make a list`, `WriteStrings`) sigue igual.
</details>

### 3. La app ve el ángulo real *(reto)*

**Objetivo**: cuando mueves el servo con los pulsadores de la protoboard, la app no se entera. Haz que el ESP32 comunique a la app el ángulo real del servo y muéstralo en una etiqueta.

**Funciona si**: manteniendo pulsado un pulsador físico, la etiqueta de la app sigue el ángulo, de 0 a 180.

<details>
<summary>Pista</summary>

El capítulo usa una sola característica, en la que escribe el teléfono. Añade una segunda con la propiedad **Notify** (con un UUID nuevo) y, cada vez que cambie el ángulo, llama a `setValue()` y `notify()` sobre ella. En la app, tras la conexión, regístrate en esa característica con `RegisterForStrings` y muestra el valor en el evento `StringsReceived`. El Capítulo 6 explica este esquema en detalle.
</details>

---

## Problemas comunes

Para problemas al cargar el sketch o con el Monitor Serie, consulta también el cuaderno del Capítulo 1.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| El sketch no compila: falta la librería del servo | La librería `ESP32Servo` no está instalada | Desde el Gestor de librerías instala **ESP32Servo** de Kevin Harrington / John K. Bennett |
| El servo no se mueve en absoluto | El cable de señal no está en el GPIO 18, o el cable rojo no está a 5V | Cable amarillo (o naranja) al GPIO 18, rojo al pin V5, marrón a GND |
| El servo da tirones, o el ESP32 se reinicia solo | El servo consume más corriente de la que puede dar el puerto USB del ordenador | Alimenta el servo con una fuente externa de 5V, conectando su GND también a un pin GND del ESP32 |
| El servo tiembla incluso con el teléfono en plano | Las lecturas de inclinación nunca son exactamente cero | La app tiene una zona muerta de -1 a 1: amplíala un poco, por ejemplo de -1,5 a 1,5 |
| El servo gira al revés que el teléfono | Depende de cómo sujetes el teléfono y de cómo esté montado el servo | **No es una avería**; si prefieres el otro sentido, cambia el signo del valor en la app |
| `ESP32-Servo` no aparece al pulsar Scan | Bluetooth o ubicación apagados en el teléfono, la app no tiene permisos, o ya hay otro teléfono conectado | Activa Bluetooth y ubicación, concede los permisos, desconecta el otro teléfono; con BLE **no** se empareja en los ajustes del teléfono |
| Después de Disconnect el ESP32 ya no aparece | No se ha reiniciado el advertising | Mantén la llamada `BLEDevice::startAdvertising()` en `onDisconnect`; mientras tanto, pulsa el botón EN/RESET de la placa |
| Conectado, pero el servo no sigue al teléfono | El Clock no está activo, o el bloque usa `WriteString` en lugar de `WriteStrings`, o los UUID no coinciden | Activa el Clock en `Connected`, usa `WriteStrings` con `make a list`, copia los UUID del sketch |

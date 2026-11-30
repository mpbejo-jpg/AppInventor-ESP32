# Capítulo 2 – Cuaderno de trabajo

Material adicional para el Capítulo 2 de *App Inventor & ESP32* (**Monitorizar la luz ambiental: sensor de luz y consulta por Bluetooth**): el capítulo de un vistazo, algunos ejercicios para hacer por tu cuenta y una tabla para resolver los problemas más comunes.

---

## El capítulo de un vistazo

| | |
|---|---|
| **Nivel** | Principiante |
| **Tiempo estimado** | **El capítulo**: 1–1,5 horas aprox. (cableado 15 min, sketch local 20 min, sketch Bluetooth y app 45 min)<br>**Los ejercicios de abajo**: unos 30 minutos cada uno |
| **Antes** | Capítulo 1 |
| **Qué necesitas** | Placa ESP32, fotorresistencia (LDR), resistencia de 10 kΩ, resistencia de 220 Ω, LED rojo, protoboard y cables, un teléfono Android |
| **Conceptos nuevos** | Entrada analógica y `analogRead` · divisor de tensión · resistencia pull-down · umbral · comunicación de pregunta y respuesta (el teléfono pregunta con `?`, el ESP32 responde) · componente `Clock` · `ReceiveText` · `HorizontalArrangement` usado como "pseudo-LED" de color |
| **Al final sabrás** | leer un sensor analógico, reaccionar a un umbral y pedir un valor al ESP32 desde el teléfono a intervalos regulares |

---

## Pruébalo tú

Tres variantes del proyecto del capítulo, de la más fácil a la más difícil. No hay instrucciones paso a paso: parte del sketch y de la app del capítulo y modifícalos. Abre las pistas solo si te atascas.

### 1. Muestra el número

**Objetivo**: el pseudo-LED solo dice "oscuro" o "luz". Añade a la app una etiqueta que muestre también el **valor** que envía el ESP32.

**Funciona si**: el número de la app cambia al tapar y destapar la fotorresistencia, y coincide con el del Monitor Serie.

<details>
<summary>Pista</summary>

La app ya recibe el valor con `ReceiveText` para decidir el color del pseudo-LED. Solo necesitas una nueva `Label` y un bloque más que escriba en ella el texto recibido.
</details>

### 2. Cambia el umbral desde el teléfono

**Objetivo**: en el capítulo el umbral está fijo en el sketch (`LIGHT_THRESHOLD`). Añade a la app un `TextBox` y un botón **Set**, para enviar un nuevo umbral al ESP32 sin volver a cargar el sketch.

**Funciona si**: después de enviar un umbral más alto o más bajo, el LED se enciende con más o menos luz, y el Monitor Serie muestra el nuevo valor.

<details>
<summary>Pista</summary>

El ESP32 ya escucha el carácter `?`. Elige otro mensaje para el nuevo comando, por ejemplo una `T` seguida del número (`T1500`). En el sketch, cuando el primer carácter sea `T`, lee el resto del texto con `toInt()` y guárdalo en una variable que sustituya al umbral fijo (`LIGHT_THRESHOLD` es una `const`, así que no puede cambiar).

Recuerda que la app también compara el valor con el mismo umbral, 1500, para colorear el pseudo-LED: en los bloques sustituye ese número por una variable global, actualizada al pulsar **Set**.
</details>

### 3. Se acabó el parpadeo *(reto)*

**Objetivo**: cuando la luz está justo en el umbral, el LED puede encenderse y apagarse sin parar. Haz que el cambio sea limpio: el LED se enciende por debajo de un valor y se apaga solo por encima de un valor **más alto**.

**Funciona si**: al pasar la mano despacio sobre la fotorresistencia, el LED cambia de estado una sola vez, sin parpadear.

<details>
<summary>Pista</summary>

Usa dos umbrales en lugar de uno, separados unos cientos de puntos, y una variable que recuerde si el LED está encendido. Si el LED está apagado, comprueba solo el umbral bajo; si está encendido, solo el alto. Esta técnica se llama **histéresis**: también la usan los termostatos.
</details>

---

## Problemas comunes

Para problemas al cargar el sketch o con el Monitor Serie, consulta también el cuaderno del Capítulo 1.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| El Monitor Serie siempre muestra 0 | La fotorresistencia no está conectada a 3.3V, o el punto de lectura no está en el GPIO 4 | Un extremo de la fotorresistencia va a 3.3V y el otro al GPIO 4, junto con la resistencia de 10 kΩ |
| Los valores saltan al azar | Falta la resistencia de 10 kΩ o no está conectada a GND, así que el pin queda "al aire" | Comprueba que el otro extremo de la resistencia de 10 kΩ vaya a GND |
| La lógica está invertida: el LED se enciende con luz y se apaga a oscuras | La fotorresistencia y la resistencia de 10 kΩ están intercambiadas | La fotorresistencia va a 3.3V y la resistencia de 10 kΩ a GND |
| El LED no se enciende nunca, ni siquiera a oscuras | El umbral no se ajusta a la luz de tu habitación | Lee los valores reales en el Monitor Serie tapando y destapando el sensor, y ajusta `LIGHT_THRESHOLD` (y el 1500 de los bloques de la app) |
| El LED no se enciende pero los valores son correctos | LED colocado al revés o no conectado al GPIO 2 | Pata larga hacia el GPIO 2 a través de la resistencia de 220 Ω, pata corta a GND |
| `ESP32_Light_Sensor` no aparece en la lista de la app | El dispositivo no se ha emparejado | Empareja primero `ESP32_Light_Sensor` en los ajustes Bluetooth del teléfono y luego abre la app |
| Conectado, pero el pseudo-LED nunca cambia de color | El `Clock` no está activo, así que la app nunca envía `?` | Comprueba que el Clock se active tras la conexión; en el Monitor Serie deberías ver llegar las peticiones |
| Después de cambiar `LIGHT_THRESHOLD`, el pseudo-LED y el LED real no coinciden | La app compara el valor con su propio umbral, 1500, escrito en los bloques | Cambia el número también en el bloque `Clock1.Timer`, para que coincida con el sketch |

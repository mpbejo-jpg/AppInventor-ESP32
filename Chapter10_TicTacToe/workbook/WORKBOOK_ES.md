# Capítulo 10 – Cuaderno de trabajo

Material adicional para el Capítulo 10 de *App Inventor & ESP32* (**Tres en raya en la pantalla táctil ILI9341: local y en red por Wi-Fi**): el capítulo de un vistazo, algunos ejercicios para hacer por tu cuenta y una tabla para resolver los problemas más comunes.

---

## El capítulo de un vistazo

| | |
|---|---|
| **Nivel** | Intermedio |
| **Tiempo estimado** | **El capítulo**: 3 horas aprox. (User_Setup.h y calibración táctil 30 min, cableado 20 min, juego local 45 min, juego en red y app 1,5 horas)<br>**Los ejercicios de abajo**: unos 30–90 minutos cada uno |
| **Antes** | Capítulo 9 |
| **Qué necesitas** | Placa ESP32, pantalla TFT SPI de 2.8" con ILI9341 y táctil XPT2046, protoboard y cables, un teléfono Android |
| **Conceptos nuevos** | Pantalla TFT a color en el bus SPI · la librería `TFT_eSPI` y su archivo `User_Setup.h` · calibración táctil (`calData`) · dibujar formas y texto · una cuadrícula 3×3 en un array de dos dimensiones · comprobar filas, columnas y diagonales · un servidor web con varias direcciones y respuestas JSON · una única función que decide cada jugada (`makeMove`) · el componente `Canvas` y la consulta periódica con un `Clock` |
| **Al final sabrás** | dibujar una interfaz en una pantalla táctil, escribir las reglas de un juego y mantener sincronizados dos dispositivos mediante un único "árbitro" |

---

## Pruébalo tú

Tres variantes del proyecto del capítulo, de la más fácil a la más difícil. No hay instrucciones paso a paso: parte del sketch y de la app del capítulo y modifícalos. Abre las pistas solo si te atascas.

### 1. Nueva partida desde el teléfono

**Objetivo**: al final de una partida, solo un toque en la pantalla empieza otra. Añade a la app un botón **New game** que haga lo mismo.

**Funciona si**: después de una victoria o un empate, al pulsar New game en la app la cuadrícula se vacía en las dos pantallas.

<details>
<summary>Pista</summary>

El sketch ya tiene la dirección `/reset`: solo hay que cambiar la app. El botón llama a `Web1.Get` sobre `http://` + IP + `/reset`. Recuerda que `GotText` recibe todas las respuestas: mira la `url` para tratar también esta.
</details>

### 2. El marcador

**Objetivo**: el ESP32 cuenta las victorias de X, las de O y los empates. El marcador aparece en la pantalla y en la app.

**Funciona si**: después de unas cuantas partidas, la pantalla y la app muestran los mismos tres números.

<details>
<summary>Pista</summary>

Añade al sketch tres contadores y aumenta el correcto donde se decide el resultado de la partida. Añádelos al JSON que construye `buildStateJson()`, por ejemplo `"xWins":2`. En la app la respuesta de `/state` ya se decodifica: lee las nuevas claves y muéstralas en una etiqueta.
</details>

### 3. Juega contra el ESP32 *(reto)*

**Objetivo**: en la versión local, haz que el ESP32 juegue como O por sí solo: después de cada jugada de X, elige una casilla y juega.

**Funciona si**: puedes jugar una partida entera tú solo contra la pantalla, y el ESP32 nunca juega en una casilla ocupada.

<details>
<summary>Pista</summary>

Empieza por lo sencillo: elige una casilla libre al azar. Luego hazlo más listo, en este orden: si O puede ganar con una jugada, juega ahí; si no, si X está a punto de ganar, bloquéalo; si no, toma el centro y luego una esquina. Para probar "si juego aquí, ¿gano?", pon el símbolo en la casilla, llama a `checkWinner()` y vuelve a vaciar la casilla.
</details>

---

## Problemas comunes

Para problemas al cargar el sketch o con el Monitor Serie, consulta también el cuaderno del Capítulo 1.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| El sketch no compila, o la pantalla se queda en blanco | No se ha configurado `User_Setup.h` de `TFT_eSPI` | Activa `ILI9341_DRIVER`, comenta los pines del ESP8266 y pon los pines del ESP32 como se indica al principio del capítulo |
| La pantalla sigue en blanco incluso tras la configuración | Un cable de control está mal | CS al GPIO 5, RESET al GPIO 4, DC al GPIO 2, SDI al GPIO 23, SCK al GPIO 18, SDO al GPIO 19 |
| El toque pone el símbolo en la casilla equivocada, o en espejo | Los valores de calibración no son los de tu pantalla | Ejecuta una vez el ejemplo `Touch_calibrate` de `TFT_eSPI` y copia sus cinco números en `calData` |
| El táctil no responde en absoluto | T_CS no está en el GPIO 21, o `TOUCH_CS` no está definido en `User_Setup.h` | T_CS al GPIO 21 y `#define TOUCH_CS 21` en `User_Setup.h` |
| En la Parte 2 la pantalla se queda oscura | La retroiluminación sigue a 3.3V en lugar de en el GPIO 15 | En la Parte 2 conecta el pin LED de la pantalla al GPIO 15 |
| La app muestra *"Invalid Ip Address!"* | La casilla de la dirección IP está vacía | Escribe `192.168.4.1` y pulsa Start |
| La app muestra un error en cada petición | El teléfono no está en la red del ESP32 | Conéctate a `TicTacToe_ESP32` (contraseña `tictactoe123`) y confirma "mantener conexión" cuando Android te avise |
| La app rechaza tu jugada | **El juego funciona así**: X siempre empieza y juega en la pantalla, O juega en la app, y las casillas ocupadas no se pueden usar | Espera tu turno y elige una casilla libre |
| Las jugadas de la pantalla aparecen en la app con un pequeño retraso | **La app funciona así**: pide el estado cada medio segundo | No hace falta hacer nada |

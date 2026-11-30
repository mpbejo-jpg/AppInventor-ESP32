# Capítulo 3 – Cuaderno de trabajo

Material adicional para el Capítulo 3 de *App Inventor & ESP32* (**Semáforo inteligente: ciclo automático y llamada peatonal por Bluetooth**): el capítulo de un vistazo, algunos ejercicios para hacer por tu cuenta y una tabla para resolver los problemas más comunes.

---

## El capítulo de un vistazo

| | |
|---|---|
| **Nivel** | Principiante |
| **Tiempo estimado** | **El capítulo**: 1,5 horas aprox. (cableado 20 min, sketch local 20 min, sketch Bluetooth y app 50 min)<br>**Los ejercicios de abajo**: unos 30–45 minutos cada uno |
| **Antes** | Capítulos 1 y 2 |
| **Qué necesitas** | Placa ESP32, LED rojo, amarillo y verde, tres resistencias de 220 Ω, pulsador, protoboard y cables, un teléfono Android |
| **Conceptos nuevos** | Un ciclo de fases con tiempos fijos · bucles `for` que revisan las entradas durante una pausa · una petición recordada en una variable (`pedestrianCallActive`) · Bluetooth en ambos sentidos: la app envía `P`, el ESP32 envía `G`, `Y` o `R` en cada cambio de fase · tres indicadores de color en la app |
| **Al final sabrás** | crear un programa que pasa de una fase a otra por sí solo y reacciona a las peticiones de un pulsador o del teléfono |

---

## Pruébalo tú

Tres variantes del proyecto del capítulo, de la más fácil a la más difícil. No hay instrucciones paso a paso: parte del sketch y de la app del capítulo y modifícalos. Abre las pistas solo si te atascas.

### 1. "Petición recibida"

**Objetivo**: después de pulsar el botón de petición de cruce en la app, nada te indica que la petición se ha aceptado. Haz que el botón se ponga gris y quede desactivado hasta que llegue el rojo, y luego se vuelva a activar.

**Funciona si**: el botón queda desactivado desde que lo pulsas hasta que se enciende el indicador rojo de la app.

<details>
<summary>Pista</summary>

Solo hay que cambiar la app. En el bloque `Click` del botón, después de enviar `P`, pon su propiedad `Enabled` en falso. En el bloque que recibe las letras del ESP32, cuando la letra sea `R`, vuelve a ponerla en verdadero.
</details>

### 2. Modo noche

**Objetivo**: añade a la app un botón **Night** y un botón **Day**. En modo noche el semáforo solo hace parpadear el amarillo; en modo día vuelve al ciclo normal.

**Funciona si**: después de Night solo parpadea el LED amarillo, la app muestra el indicador amarillo, y después de Day vuelve el ciclo verde–amarillo–rojo.

<details>
<summary>Pista</summary>

Elige dos letras nuevas, por ejemplo `N` y `D`. En `checkInputs()` cambian una variable `bool`, igual que `P` cambia `pedestrianCallActive`. Al principio de `loop()`, si el modo noche está activo, haz parpadear el amarillo y sáltate el ciclo normal. Sigue llamando a `checkInputs()` durante el parpadeo, o el ESP32 nunca oirá la `D`.
</details>

### 3. Un semáforo sin `delay()` *(reto)*

**Objetivo**: en el sketch del capítulo, los 3 o 5 segundos de rojo son un único `delay()`: durante el rojo el ESP32 no revisa ni el pulsador ni el Bluetooth. Reescribe el ciclo para que las entradas se revisen **siempre**, también durante el rojo.

**Funciona si**: una petición hecha durante el rojo no se pierde y alarga el rojo **siguiente**.

<details>
<summary>Pista</summary>

En lugar de esperar, recuerda en qué fase estás y cuándo empezó (`millis()`). En cada vuelta de `loop()` revisa las entradas y luego comprueba si el tiempo de la fase actual ha terminado: solo entonces pasa a la fase siguiente. Esta forma de escribir programas se llama **máquina de estados**, y la volverás a encontrar en los capítulos siguientes.
</details>

---

## Problemas comunes

Para problemas al cargar el sketch o con el Monitor Serie, consulta también el cuaderno del Capítulo 1.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| Los colores se encienden en el orden equivocado | Dos LED están en pines intercambiados | Rojo en el GPIO 4, amarillo en el GPIO 2, verde en el GPIO 15 |
| Un LED no se enciende nunca | LED colocado al revés, falta la resistencia o pin equivocado | Pata larga hacia el GPIO a través de la resistencia de 220 Ω, pata corta a GND |
| Un pequeño LED azul de la placa parpadea junto con el amarillo | En muchas placas ESP32 el GPIO 2 también controla un LED integrado | **No es una avería**: puedes ignorarlo |
| Al pulsar durante el rojo no pasa nada | **El sketch funciona así**: las entradas solo se revisan durante el verde y el amarillo | Pulsa durante el verde o el amarillo; el ejercicio 3 muestra cómo cambiarlo |
| Tras la petición el rojo no se alarga | La petición se usa en el **próximo** rojo, no en el actual | Pulsa durante el verde o el amarillo y espera al rojo: dura 5 segundos en lugar de 3 |
| `ESP32_HelloWorld` no aparece en la lista de la app | El dispositivo no se ha emparejado | Empareja primero `ESP32_HelloWorld` en los ajustes Bluetooth del teléfono y luego abre la app |
| El teléfono muestra dos dispositivos `ESP32_HelloWorld` | El Capítulo 1 usaba el mismo nombre: si usaste otra placa, el emparejamiento antiguo sigue ahí | Elimina el emparejamiento antiguo en los ajustes Bluetooth del teléfono, o elige el dispositivo correcto |
| Conectado, pero los tres indicadores nunca cambian | El `Clock` no está activo, o la app no reconoce las letras | Comprueba que el Clock se active tras la conexión y que los bloques comparen el texto con `R`, `Y` y `G` |

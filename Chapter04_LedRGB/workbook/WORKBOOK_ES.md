# Capítulo 4 – Cuaderno de trabajo

Material adicional para el Capítulo 4 de *App Inventor & ESP32* (**Control avanzado del color: LED RGB, potenciómetro y deslizadores en el móvil**): el capítulo de un vistazo, algunos ejercicios para hacer por tu cuenta y una tabla para resolver los problemas más comunes.

---

## El capítulo de un vistazo

| | |
|---|---|
| **Nivel** | Principiante |
| **Tiempo estimado** | **El capítulo**: 1,5 horas aprox. (cableado 20 min, sketch local 20 min, sketch Bluetooth y app 50 min)<br>**Los ejercicios de abajo**: unos 30–45 minutos cada uno |
| **Antes** | Capítulos 1 y 2 |
| **Qué necesitas** | Placa ESP32, LED RGB de cátodo común, potenciómetro lineal de 10 kΩ, tres pulsadores, tres resistencias de 220 Ω, protoboard y cables, un teléfono Android |
| **Conceptos nuevos** | PWM y brillo de 0 a 255 (`ledcWrite`, `analogWrite`) · potenciómetro y `map()` de 0–4095 a 0–255 · mezcla de rojo, verde y azul · un filtro de tolerancia para que dos controles no se pisen · un comando de texto con varios números (`C255,128,0`) y `parseInt()` · el componente `Slider` |
| **Al final sabrás** | regular el brillo de un LED, mezclar colores y hacer que un control físico y el teléfono trabajen juntos sobre el mismo valor |

---

## Pruébalo tú

Tres variantes del proyecto del capítulo, de la más fácil a la más difícil. No hay instrucciones paso a paso: parte del sketch y de la app del capítulo y modifícalos. Abre las pistas solo si te atascas.

### 1. Vista previa del color

**Objetivo**: añade a la app un rectángulo de color que muestre siempre el color que estás mezclando con los tres deslizadores.

**Funciona si**: al mover los deslizadores, el rectángulo de la app toma el mismo color que el LED.

<details>
<summary>Pista</summary>

Solo hay que cambiar la app. Un `HorizontalArrangement` con una altura fija sirve como rectángulo. En el cajón **Colors** está el bloque `make color`, que recibe una lista de tres números (rojo, verde, azul): úsalo con las tres variables globales de los deslizadores y pon el resultado como `BackgroundColor`.
</details>

### 2. Un arcoíris que se difumina

**Objetivo**: añade a la app un botón **Rainbow**. Al pulsarlo, el LED empieza a pasar despacio y sin parar por todos los colores; al mover un deslizador, el efecto se detiene y vuelve el color elegido.

**Funciona si**: después de Rainbow el color cambia solo de forma gradual, y el primer movimiento de un deslizador detiene el efecto.

<details>
<summary>Pista</summary>

La app ya envía comandos que empiezan por `C`. Elige una letra nueva, por ejemplo `R`, y guárdala en una variable en el sketch. Mientras el efecto esté activo, en cada vuelta del loop cambia un poco los tres valores (uno sube mientras otro baja). Cuando llegue un comando `C`, desactiva el efecto.
</details>

### 3. Los deslizadores siguen al potenciómetro *(reto)*

**Objetivo**: ahora la app envía colores al ESP32, pero si giras el potenciómetro los deslizadores no se mueven. Haz que el ESP32 envíe el nuevo color a la app, para que los deslizadores muestren siempre el color real del LED.

**Funciona si**: al girar el potenciómetro, el deslizador del color seleccionado se mueve solo en la app.

<details>
<summary>Pista</summary>

En el ESP32, cuando el potenciómetro cambie de verdad un valor (dentro del filtro de tolerancia), envía los tres valores al teléfono con `SerialBT.println()`, por ejemplo como `255,128,0`.

En la app necesitas lo que viste en el Capítulo 2: un `Clock` que compruebe `BytesAvailableToReceive` y lea el texto con `ReceiveText`. Divide el texto por las comas (bloque `split` del cajón **Text**) y pon la `ThumbPosition` de los tres deslizadores. Cuidado: mover un deslizador desde los bloques dispara `PositionChanged`, que vuelve a enviar el color al ESP32.
</details>

---

## Problemas comunes

Para problemas al cargar el sketch o con el Monitor Serie, consulta también el cuaderno del Capítulo 1.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| Los colores están intercambiados (el rojo sale verde, etc.) | Tu LED RGB tiene otro orden de pines | Revisa los pines de tu LED: el orden típico es Rojo, Cátodo, Verde, Azul; no se rompe nada, basta con mover los cables |
| El LED está encendido cuando debería estar apagado y los colores parecen invertidos | El LED es de **ánodo común**, no de cátodo común | Usa un LED de cátodo común, con la pata más larga a GND |
| El potenciómetro no cambia nada | La pata central no está en el GPIO 34, o las exteriores no están en 3.3V y GND | Pata central (cursor) al GPIO 34, patas exteriores una a 3.3V y la otra a GND |
| El potenciómetro cambia el color equivocado | Solo cambia el color elegido con los pulsadores; al arrancar es el rojo | Pulsa el botón del color que quieras ajustar: GPIO 4 rojo, GPIO 2 verde, GPIO 15 azul |
| El potenciómetro funciona "al revés" | Las dos patas exteriores están intercambiadas | **No es una avería**; si prefieres el otro sentido, intercambia los dos cables exteriores |
| El color elegido en la app vuelve atrás solo al cabo de un momento | El ruido eléctrico del potenciómetro supera la tolerancia del filtro | En el sketch sube la tolerancia de `> 2` a `> 4` o `> 5` |
| `ESP32_RGB_Ctrl` no aparece, o la app se cierra con un error | El dispositivo no se ha emparejado | Empareja primero `ESP32_RGB_Ctrl` en los ajustes Bluetooth del teléfono y luego abre la app |
| Los tres deslizadores no aparecen | Los deslizadores solo se muestran tras la conexión | Elige `ESP32_RGB_Ctrl` de la lista: aparecen cuando la conexión tiene éxito |

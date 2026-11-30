# Capítulo 8 – Cuaderno de trabajo

Material adicional para el Capítulo 8 de *App Inventor & ESP32* (**Sensor de aparcamiento: medición con sensor láser, LED RGB y señal acústica por BLE**): el capítulo de un vistazo, algunos ejercicios para hacer por tu cuenta y una tabla para resolver los problemas más comunes.

---

## El capítulo de un vistazo

| | |
|---|---|
| **Nivel** | Intermedio |
| **Tiempo estimado** | **El capítulo**: 2 horas aprox. (cableado 15 min, sketch local 30 min, sketch BLE 30 min, app 45 min)<br>**Los ejercicios de abajo**: unos 30–60 minutos cada uno |
| **Antes** | Capítulo 4 (LED RGB) y Capítulos 5–6 (BLE) |
| **Qué necesitas** | Placa ESP32, sensor de distancia VL53L1X, LED RGB de cátodo común, tres resistencias de 220 Ω, protoboard y cables, un teléfono Android |
| **Conceptos nuevos** | Sensor láser de tiempo de vuelo y librería `SparkFun_VL53L1X` · un color gradual del verde al rojo con `map()` · una característica con **Notify** que envía cada nueva medida · el componente `Sound` y un archivo de audio en Media · un `Clock` cuyo intervalo cambia con la distancia (`UpdateBeepInterval`) |
| **Al final sabrás** | medir una distancia con precisión, convertir un número en un color y un sonido graduales, y cambiar los tiempos de una app mientras funciona |

---

## Pruébalo tú

Tres variantes del proyecto del capítulo, de la más fácil a la más difícil. No hay instrucciones paso a paso: parte del sketch y de la app del capítulo y modifícalos. Abre las pistas solo si te atascas.

### 1. Una distancia de colores

**Objetivo**: en la app muestra la distancia en centímetros en lugar de milímetros, y colorea la etiqueta: verde a más de 50 cm, amarillo entre 20 y 50 cm, rojo por debajo de 20 cm.

**Funciona si**: al acercar la mano al sensor, el número baja y el color de la etiqueta pasa de verde a amarillo y a rojo.

<details>
<summary>Pista</summary>

Solo hay que cambiar la app. En el bloque que recibe la distancia, divide entre 10 y redondea el resultado. Luego usa un `if … else if … else` para elegir el `TextColor` de la etiqueta.
</details>

### 2. ¡Stop!

**Objetivo**: por debajo de 10 cm el LED de la protoboard no debe estar solo en rojo: debe **parpadear** en rojo rápido, como un aviso de verdad.

**Funciona si**: por debajo de 10 cm el LED parpadea en rojo; por encima de 10 cm vuelve al color gradual normal.

<details>
<summary>Pista</summary>

El sketch ya tiene `DIST_NEAR = 100` (10 cm). Cuando la distancia sea menor, enciende y apaga el rojo con `millis()` en lugar de `delay()`, para que las medidas y las notificaciones BLE sigan funcionando.
</details>

### 3. Elige la distancia de aviso *(reto)*

**Objetivo**: el pitido empieza a menos de 1 metro, y a 1 metro el LED está totalmente verde. Deja que el usuario elija esta distancia desde la app (por ejemplo 50 cm para un garaje pequeño) y envíala también al ESP32.

**Funciona si**: después de poner 50 cm, el pitido empieza solo a menos de 50 cm y el LED está totalmente verde a partir de 50 cm.

<details>
<summary>Pista</summary>

El límite lejano está escrito dos veces: `DIST_FAR = 1000` en el sketch y el mismo valor en la app, usado por `UpdateBeepInterval`. En la app, sustitúyelo por una variable global tomada de un `TextBox` o de un `Slider`. En el sketch, añade una característica con la propiedad **Write** que reciba el nuevo valor y lo guarde en una variable en lugar de la `const`.
</details>

---

## Problemas comunes

Para problemas al cargar el sketch o con el Monitor Serie, consulta también el cuaderno del Capítulo 1.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| El sketch no compila: falta la librería del sensor | La librería de SparkFun no está instalada | Desde el Gestor de librerías instala **SparkFun VL53L1X** de SparkFun Electronics |
| El Monitor Serie muestra *"Error: VL53L1X not detected"* y no pasa nada más | El sensor no responde en el bus I2C | VIN a 3.3V, GND a GND, SCL al GPIO 22, SDA al GPIO 21; revisa las serigrafías de tu módulo, porque el orden de los pines cambia según el fabricante |
| La distancia es extraña o siempre igual | La ventanilla del sensor está tapada (por ejemplo por la película protectora) o sucia | Quita la película protectora, si la hay, y limpia la ventanilla |
| La distancia salta con algunos objetos | Las superficies muy oscuras o brillantes, o el sol fuerte, molestan al láser | Prueba con un objeto claro y mate, lejos de la luz directa del sol |
| Los colores del LED están intercambiados | Los colores del LED están en pines equivocados, o tu LED tiene otro orden de pines | Rojo en el GPIO 25, verde en el GPIO 26, azul en el GPIO 27, pata más larga (cátodo) a GND |
| El teléfono nunca pita | **La app funciona así** a más de 1 metro, o el volumen del teléfono está bajo | Acerca la mano a menos de un metro y sube el volumen multimedia del teléfono |
| El pitido no se oye en absoluto | El archivo `beep.wav` no está en Media, o no está puesto como `Source` de `Sound1` | Sube `beep.wav` a Media y elígelo en la propiedad `Source` |
| `ESP32_ParkingSensor` no aparece en el escaneo | Bluetooth o ubicación apagados, o hay otro teléfono conectado | Activa Bluetooth y ubicación, concede los permisos, desconecta el otro teléfono |

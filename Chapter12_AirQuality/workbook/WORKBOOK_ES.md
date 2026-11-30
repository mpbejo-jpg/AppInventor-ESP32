# Capítulo 12 – Cuaderno de trabajo

Material adicional para el Capítulo 12 de *App Inventor & ESP32* (**Monitorización de la calidad del aire (SDS011 + Google Sheets)**): el capítulo de un vistazo, algunos ejercicios para hacer por tu cuenta y una tabla para resolver los problemas más comunes.

---

## El capítulo de un vistazo

| | |
|---|---|
| **Nivel** | Intermedio |
| **Tiempo estimado** | **El capítulo**: 3–3,5 horas aprox. (hoja de Google y Apps Script 45 min, cableado 20 min, sketch 1 hora, app 1 hora)<br>**Los ejercicios de abajo**: unos 30–90 minutos cada uno |
| **Antes** | Capítulos 9 y 11 (servidor web, configuración por punto de acceso, `Preferences`) |
| **Qué necesitas** | Placa ESP32, sensor de partículas SDS011, pulsador, LED con resistencia de 220–330 Ω, protoboard y cables, un teléfono Android, una cuenta de Google |
| **Conceptos nuevos** | PM2.5 y PM10 · comunicación serie (UART) con TX y RX cruzados, y un segundo puerto serie por hardware · lectura de una trama de datos y comprobación del checksum · una hoja de Google usada como base de datos · una Web App de Apps Script (`doGet`) que escribe filas, envía correos y devuelve JSON · publicar y volver a publicar una Web App · el componente `Chart` · el historial entre dos fechas |
| **Al final sabrás** | registrar en línea y gratis los datos de un sensor, recibir una alarma por correo y consultar el historial en un gráfico en el teléfono, también fuera de casa |

---

## Pruébalo tú

Tres variantes del proyecto del capítulo, de la más fácil a la más difícil. No hay instrucciones paso a paso: parte del sketch, del script y de la app del capítulo y modifícalos. Abre las pistas solo si te atascas.

### 1. La media del periodo

**Objetivo**: en la pantalla Charts, después de una búsqueda, muestra en una etiqueta la media de PM2.5 y PM10 del periodo elegido.

**Funciona si**: al buscar un periodo con datos, la etiqueta muestra dos medias razonables, que cambian si cambias las fechas.

<details>
<summary>Pista</summary>

Solo hay que cambiar la app. La respuesta de `mode=history` ya se decodifica en una lista de registros, cada uno con `pm25` y `pm10`. Recorre la lista con un bloque `for each item`, suma los valores en dos variables locales y divide por la longitud de la lista. Cuidado con la lista vacía: no dividas por cero.
</details>

### 2. La última lectura en la pantalla principal

**Objetivo**: al abrir la app, la pantalla principal muestra los últimos PM2.5 y PM10 registrados, con la hora de la lectura.

**Funciona si**: al abrir la app, los valores coinciden con la última fila de la hoja.

<details>
<summary>Pista</summary>

Añade al script un nuevo `mode`, por ejemplo `mode=last`, que lea la última fila de la hoja y la devuelva en JSON, como hace `getHistory()` con varias filas. Recuerda publicar una **nueva versión** de la implementación, o el cambio no tendrá efecto. En la app, llama a esta dirección en `Screen1.Initialize`.
</details>

### 3. Deja descansar al sensor *(reto)*

**Objetivo**: el ventilador y el láser del SDS011 funcionan todo el tiempo, aunque la lectura se haga cada 5 minutos. Pon el sensor en reposo entre lecturas, y despiértalo unos 30 segundos antes de cada lectura.

**Funciona si**: entre lecturas el ventilador del SDS011 se detiene, y los valores enviados a la hoja siguen siendo válidos.

<details>
<summary>Pista</summary>

El SDS011 acepta comandos por su línea RX: uno lo pone en reposo y otro lo despierta (busca "SDS011 sleep command" en la documentación del sensor). Son tramas de 19 bytes que empiezan por `0xAA 0xB4` y terminan con un checksum y `0xAB`. Envíalas con `sdsSerial.write()`. Después de despertar, el sensor necesita un tiempo antes de que la medida sea fiable: espera unos 30 segundos antes de leer.
</details>

---

## Problemas comunes

Para problemas al cargar el sketch o con el Monitor Serie, consulta también el cuaderno del Capítulo 1.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| El Monitor Serie muestra *"SDS011: no valid frame received within timeout."* | TX y RX no están cruzados, o el sensor no tiene alimentación | TXD del sensor al GPIO 16, RXD al GPIO 17, 5V a 5V, GND a GND |
| El ventilador del SDS011 no gira | El sensor está alimentado a 3.3V en lugar de 5V | Conecta el pin 5V del sensor al 5V del ESP32 |
| No se añaden filas a la hoja | La dirección de la Web App es incorrecta, o el acceso no está en "Cualquier usuario" | Copia otra vez la dirección desde **Implementar → Gestionar implementaciones**; comprueba que el acceso sea "Cualquier usuario" |
| Has cambiado el script, pero no cambia nada | El script no se ha vuelto a publicar | **Implementar → Gestionar implementaciones**, lápiz, **Nueva versión**: así la dirección sigue siendo la misma |
| El correo de alarma no llega | No se concedió el permiso para enviar correos, o el umbral es más alto que la lectura | Vuelve a autorizar el script; para probar pon un umbral más bajo; revisa también la carpeta de spam |
| Llega un solo correo aunque el aire siga siendo malo | **El sketch funciona así**: un correo por cada superación, y como mucho uno por hora | No hace falta hacer nada |
| Las horas de la hoja están desfasadas una o más horas | La zona horaria del script no es la tuya | En Apps Script, **Configuración del proyecto**, elige tu zona horaria |
| La pantalla Parameters no guarda | El teléfono no está en la misma red que el ESP32 | Vuelve a conectar el teléfono a la red de casa; la IP se lee de la celda E1 de la hoja |
| El gráfico está vacío | No hay lecturas en las fechas elegidas, o la primera fila de la hoja no es la de los encabezados | Elige fechas con datos; la primera fila debe contener `Timestamp`, `PM2_5`, `PM10` |
| Tras cambiar de router el ESP32 ya no se conecta | Siguen guardadas las credenciales Wi-Fi antiguas | Mantén pulsado el botón de reset (GPIO 27) 5 segundos y repite la primera configuración con la red `AirQuality_Setup` |

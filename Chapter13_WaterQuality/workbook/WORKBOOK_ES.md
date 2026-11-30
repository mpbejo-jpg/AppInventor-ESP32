# Capítulo 13 – Cuaderno de trabajo

Material adicional para el Capítulo 13 de *App Inventor & ESP32* (**Monitorización de la calidad del agua (TDS, turbidez, temperatura + ThingSpeak)**): el capítulo de un vistazo, algunos ejercicios para hacer por tu cuenta y una tabla para resolver los problemas más comunes.

---

## El capítulo de un vistazo

| | |
|---|---|
| **Nivel** | Intermedio |
| **Tiempo estimado** | **El capítulo**: 3,5–4 horas aprox. (muestras y sketch de calibración 1 hora, canal de ThingSpeak 20 min, cableado 20 min, sketch principal 45 min, app 1 hora)<br>**Los ejercicios de abajo**: unos 30–90 minutos cada uno |
| **Antes** | Capítulo 6 (DS18B20) y Capítulo 12 (configuración por punto de acceso, envío de datos en línea, gráficos) |
| **Qué necesitas** | Placa ESP32, sensor TDS ("TDS Meter Analog Sensor V1.0"), sensor de turbidez JD23-2 (tipo SEN0189), sonda DS18B20 sumergible, pulsador, LED con resistencia de 220 Ω, protoboard y cables, agua destilada, sal de cocina, harina o leche, una báscula, un teléfono Android, una cuenta gratuita de ThingSpeak |
| **Conceptos nuevos** | TDS y turbidez · calibración de sensores analógicos con muestras de referencia caseras · compensación del TDS según la temperatura · un sketch de calibración interactivo guiado desde el Monitor Serie · canales, campos y claves API de escritura y lectura de ThingSpeak · lectura de la última entrada para encontrar la dirección IP de la placa · tres gráficos a la vez · zona horaria y número máximo de resultados |
| **Al final sabrás** | convertir una tensión en una medida real mediante la calibración, y registrar y consultar varias magnitudes en una plataforma IoT |

---

## Pruébalo tú

Tres variantes del proyecto del capítulo, de la más fácil a la más difícil. No hay instrucciones paso a paso: parte del sketch y de la app del capítulo y modifícalos. Abre las pistas solo si te atascas.

### 1. La última lectura de un vistazo

**Objetivo**: al abrir la app, la pantalla principal muestra los últimos valores de TDS, turbidez y temperatura, y colorea el TDS: verde por debajo de 300 ppm, naranja de 300 a 600 ppm, rojo por encima.

**Funciona si**: al abrir la app, los valores coinciden con la última entrada del canal de ThingSpeak, con el color correcto.

<details>
<summary>Pista</summary>

Solo hay que cambiar la app. Al arrancar, la app ya lee la última entrada del canal para encontrar la dirección IP (`field4`): esa misma respuesta contiene también `field1`, `field2` y `field3`. Muéstralos en tres etiquetas y elige el `TextColor` de la del TDS con un `if … else if … else`. Las franjas de color son solo un ejemplo: adáptalas a tu uso.
</details>

### 2. Lecturas más estables

**Objetivo**: cada valor sale de un único `analogRead()`, así que puede saltar un poco de una lectura a otra. Haz más estables las lecturas analógicas.

**Funciona si**: con las sondas quietas en la misma agua, los valores enviados a ThingSpeak cambian mucho menos de una lectura a otra.

<details>
<summary>Pista</summary>

En lugar de una sola lectura, haz por ejemplo 21 separadas unos milisegundos, guárdalas en un array, ordénalas y usa la del medio (la **mediana**): una lectura errónea ya no cambia el resultado. Hazlo para los dos sensores analógicos, antes de convertir a voltios.
</details>

### 3. Ninguna lectura perdida sin Wi-Fi *(reto)*

**Objetivo**: si se cae el Wi-Fi, las lecturas de ese periodo se pierden. Guárdalas en la memoria del ESP32 y envíalas todas a ThingSpeak cuando vuelva la conexión, cada una con su hora.

**Funciona si**: al apagar el router unos minutos y volver a encenderlo, el canal muestra también las lecturas de los minutos sin Wi-Fi.

<details>
<summary>Pista</summary>

Guarda las lecturas en un array usado como búfer circular, cada una con la hora en que se tomó (para tener la hora real, mira el ejercicio 3 del Capítulo 11 sobre NTP). Cuando vuelva la conexión, envíalas con la función **bulk write** de ThingSpeak, que acepta muchas entradas en una sola petición JSON, cada una con su `created_at`. Consulta la documentación de ThingSpeak para el formato exacto y sus límites.
</details>

---

## Problemas comunes

Para problemas al cargar el sketch o con el Monitor Serie, consulta también el cuaderno del Capítulo 1.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| El Monitor Serie indica un error de la DS18B20 y falta la temperatura | La sonda no responde en el GPIO 4 | DATA del adaptador de la sonda al GPIO 4, VCC a 3.3V, GND a GND; el TDS se sigue compensando con 25 °C |
| El TDS siempre es 0 | La sonda no está conectada a la placa, no está en el agua, o AOUT no está en el GPIO 35 | Conecta la sonda al jack de la placa, sumérgela y comprueba AOUT en el GPIO 35 |
| Los valores de TDS o turbidez no tienen sentido | Las tres constantes del sketch de calibración no se copiaron en `WaterQuality.ino` | Ejecuta otra vez el sketch de calibración (comandos `T`, `A`, `D`) y copia las tres constantes que imprime |
| La turbidez cambia al mover la sonda o al encender la luz | El sensor mide luz: la luz ambiente lo altera | Haz las medidas en un recipiente oscuro, o tapa el sensor |
| En el Monitor Serie la respuesta de ThingSpeak no es 200, o el número de entrada es 0 | La Write API Key es incorrecta, o los datos se envían demasiado a menudo | Copia otra vez la Write API Key; con la cuenta gratuita no envíes más a menudo que cada 15 segundos |
| La app no encuentra la dirección IP de la placa | El canal no tiene el cuarto campo, o el Channel ID y la Read API Key son incorrectos | Crea el canal con cuatro campos (TDS, Turbidity, Temperature, Ip Address) y revisa los ajustes de la app |
| La pantalla Parameters no guarda el intervalo | El teléfono no está en la misma red que el ESP32 | Vuelve a conectar el teléfono a la red de casa y abre otra vez la app |
| Las horas de los gráficos son incorrectas | La zona horaria de la pantalla Parameters no es la tuya | Elige tu zona horaria en Parameters |
| Los gráficos muestran solo parte del periodo | El número máximo de resultados es demasiado bajo | Sube el número de resultados en Parameters, o elige un periodo más corto |
| Tras cambiar de router el ESP32 ya no se conecta | Siguen guardadas las credenciales Wi-Fi antiguas | Mantén pulsado el botón de reset (GPIO 27) 5 segundos y repite la configuración con la red `WaterQuality_Setup` |

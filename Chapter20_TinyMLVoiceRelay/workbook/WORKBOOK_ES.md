# Capítulo 20 – Cuaderno de trabajo

Material adicional para el Capítulo 20 de *App Inventor & ESP32* (**Comandos de voz con TinyML: Edge Impulse, ESP32, MQTT y Gemini**): el capítulo de un vistazo, algunos ejercicios para hacer por tu cuenta y una tabla para resolver los problemas más comunes.

---

## El capítulo de un vistazo

| | |
|---|---|
| **Nivel** | Avanzado |
| **Tiempo estimado** | **El capítulo**: 6–8 horas aprox., mejor repartidas en varias sesiones (descarga y preparación del dataset 1 hora, proyecto de Edge Impulse y entrenamiento 1,5 horas, cableado 20 min, dos sketches 2 horas, app con Gemini 2 horas)<br>**Los ejercicios de abajo**: unos 30–180 minutos cada uno |
| **Antes** | Capítulo 15 (MQTT y CloudAMQP), Capítulo 17 (OLED y Gemini) y Capítulo 19 (micrófono INMP441) |
| **Qué necesitas** | ESP32 Dev Module (ESP-WROOM-32), micrófono I2S INMP441, pantalla OLED 1.3" SH1106, módulo de 4 relés de 5V, pulsador, protoboard y cables, un teléfono Android, cuentas gratuitas en Edge Impulse y CloudAMQP, una API key de Gemini |
| **Conceptos nuevos** | TinyML: entrenamiento en la nube, inferencia en el microcontrolador · cuantización (int8) · keyword spotting y por qué es distinto del reconocimiento de voz · el dataset Google Speech Commands y un subconjunto equilibrado · un impulse de Edge Impulse: ventana de audio, bloque MFCC, clasificación · red neuronal, ciclos de entrenamiento, learning rate, data augmentation · precisión y model testing · exportar una librería de Arduino y `run_classifier()` · umbral de confianza y filtro de volumen · comandos de dos palabras con tiempo límite · un mensaje MQTT retained · frases libres interpretadas por Gemini |
| **Al final sabrás** | entrenar una pequeña red neuronal, ejecutarla en un ESP32 sin Internet y combinarla con una gran inteligencia artificial en la nube |

> ⚠️ **Seguridad**: como en los capítulos anteriores, durante los ejercicios los relés controlan solo cargas de baja tensión.

---

## Pruébalo tú

Tres variantes del proyecto del capítulo, de la más fácil a la más difícil. No hay instrucciones paso a paso: parte de los sketches, del modelo y de la app del capítulo y modifícalos. Abre las pistas solo si te atascas.

### 1. El registro de comandos de voz

**Objetivo**: el ESP32 publica cada comando de voz ejecutado en `home/relay/voice`. Muéstralos en la app en una lista, con la hora, el más reciente arriba.

**Funciona si**: después de decir algunos comandos al micrófono, la app los muestra todos con su hora.

<details>
<summary>Pista</summary>

Solo hay que cambiar la app. En el bloque que recibe los mensajes MQTT, cuando el topic sea `home/relay/voice`, añade un elemento al principio de una lista global (`insert list item` en el índice 1) con la hora del `Clock` y el texto del mensaje, y muestra la lista en un `ListView`. Guarda solo los 20 últimos elementos.
</details>

### 2. ¿Qué seguridad tiene el modelo?

**Objetivo**: cuando el ESP32 reconoce una palabra, la pantalla muestra también la probabilidad, por ejemplo *"Heard: three (92%) - on/off?"*. Luego prueba distintos valores de `CONFIDENCE_THRESHOLD`.

**Funciona si**: la pantalla muestra el porcentaje; con el umbral en 0.70 el ESP32 reacciona más fácilmente pero se equivoca más, con 0.90 se equivoca menos pero a veces no te oye.

<details>
<summary>Pista</summary>

El resultado de `run_classifier()` contiene una puntuación para cada etiqueta: el sketch ya usa la más alta para compararla con `CONFIDENCE_THRESHOLD`. Multiplícala por 100, redondéala y añádela al mensaje que se pasa a `showMessage()`. Para probar el umbral, prueba cada valor con los mismos 20 comandos y cuenta cuántos se ejecutan bien y cuántos mal.
</details>

### 3. Una palabra nueva: "stop" *(reto)*

**Objetivo**: enseña al modelo una palabra nueva, **stop**, que apaga los cuatro relés con una sola palabra.

**Funciona si**: al decir "stop", todos los relés se apagan, la pantalla lo confirma y la app actualiza el estado.

<details>
<summary>Pista</summary>

"stop" ya está en el dataset, pero el script la usa entre las palabras `unknown`: muévela de `$unknownWords` a `$keywords` y vuelve a crear la carpeta del dataset. En Edge Impulse borra los datos antiguos, sube los nuevos, vuelve a generar las características y entrena el modelo: las salidas pasan a ser nueve. Exporta otra vez la librería (mantiene el nombre `VoiceRelay_inferencing`) y, en el sketch, gestiona la nueva etiqueta: a diferencia de `on` y `off`, no necesita un número delante.
</details>

---

## Problemas comunes

Para problemas al cargar el sketch o con el Monitor Serie, consulta también el cuaderno del Capítulo 1.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| El sketch no compila: falta `VoiceRelay_inferencing` | No se ha instalado la librería exportada de Edge Impulse | **Programa → Incluir librería → Añadir biblioteca .ZIP** y elige el archivo `.zip` exportado |
| La carga falla porque el sketch es demasiado grande | El esquema de particiones deja poco espacio para el programa | **Herramientas → Flash Size → 4MB** y **Partition Scheme → Huge APP** |
| No se reconoce nunca ninguna palabra | El micrófono no está conectado como se espera, o L/R no está a GND | WS al GPIO 25, SCK al GPIO 26, SD al GPIO 33, L/R y GND a GND, VDD a 3.3V |
| No se reconoce ninguna palabra, y la habitación es ruidosa o hablas bajo | El filtro de volumen no deja pasar el audio | Pon `PRINT_AUDIO_LEVEL` en `true`, lee los niveles en el Monitor Serie y ajusta `VOICE_RMS_THRESHOLD` |
| Dos palabras dichas seguidas no se reconocen | El modelo escucha un segundo cada vez: las dos palabras acaban en la misma ventana | Haz una pausa breve entre el número y la acción |
| "on" u "off" dichos solos no hacen nada | **El sketch funciona así**: siempre hace falta antes un número; todo encendido/apagado se hace desde la app | Di el número y luego la acción, por ejemplo "three", pausa, "on" |
| La pantalla muestra *"Timeout - say a number"* | Después del número no llegó ninguna acción en 3 segundos | Di "on" u "off" en los 3 segundos siguientes al número |
| Los relés se encienden cuando deberían apagarse | Tu módulo se activa con nivel alto, no bajo | Pon `RELAY_ACTIVE_LOW` en `false` |
| La pantalla muestra *"Setup mode"* | La placa no tiene ajustes Wi-Fi o MQTT | Conéctate a `TinyML_VoiceRelay_Setup` y envía los ajustes desde la app; para empezar de cero, mantén pulsado el botón (GPIO 27) 5 segundos |
| La app no entiende las frases libres | Falta la clave de Gemini o es incorrecta, se agotó la cuota, o el idioma elegido no es el que hablas | Revisa la clave en los ajustes, elige el idioma correcto en Edit Relay y da un nombre a cada habitación |
| En Edge Impulse la precisión queda muy por debajo del 80% | Las etiquetas son incorrectas, o el entrenamiento se hizo sin data augmentation | Comprueba que las etiquetas sean las ocho previstas, activa la augmentation y vuelve a entrenar |

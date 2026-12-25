---
tipo: pregunta
id: Q-27j
fecha: 2026-12-24
autor: jose
estado: abierta
grupo: proyecto
---
# Q-27j · Huecos: reabrir los mensajes genéricos para decir que no se sabe si llegó
- qué hay que decidir: cuando una llamada tarda más de 20 s, el cliente dice que falló o que se perdió la conexión, aunque el servidor pudo haberla hecho (jugada, mensaje, reporte, segundo factor, búsqueda, sala, idioma). Opción A: el cliente pregunta al servidor cómo quedó y lo muestra, sin decir «no sabemos». Opción B: reabrir D-296j y volver a decir «No sabemos si … llegó» donde no se pueda preguntar. Opción C: dejarlo como está.
- qué se sabe: D-296j quitó esa frase en los mensajes genéricos (T-98j). El tiempo agotado se traduce a `ConnectionLostException` en `Bastion.Client.Networking/Channels/ServiceFailureTranslator.cs:19`.
- bloquea: [[T-114j-huecos-preguntar-como-quedo-una-accion|T-114j]] y los textos de [[T-127j-huecos-avisar-bien-cuando-el-idioma|T-127j]], [[T-144j-huecos-no-decir-que-la-jugada|T-144j]] y [[T-165j-huecos-no-perder-el-reporte-con|T-165j]].
- informe: problema común 5 y sección 4.

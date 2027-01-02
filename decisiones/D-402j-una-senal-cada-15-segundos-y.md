---
tipo: decision
id: D-402j
fecha: 2027-01-02
autor: jose
estado: vigente
tema: red
---
# D-402j · Una señal cada 15 segundos y 45 de silencio dan la conexión por perdida
- Jose aprobó la opción A del lote 5 de la reconexión (2027-01-02), y Angel aceptó los tiempos el mismo día ([[D-411a-senal-cada-15-segundos-y-45|D-411a]]).
- el juego manda la señal cada 15 segundos y el servidor la contesta; el juego nota el corte en 35 segundos como máximo. A los 45 de silencio el servidor cierra el canal y empieza el minuto para volver.
- porqué: con la red congelada el servidor tardaba casi tres minutos; el rival no veía nada y el ausente podía perder por tiempo.
- alternativas: dejarlo como estaba; señales en los dos sentidos, como SignalR, que habría que programar aparte.
- medido en el juego: antes, 2 minutos y 53 segundos; ahora, 33 y 44 segundos en el servidor, y 23 y 26 en el juego.
- límites: quien tiene menos reloj que eso todavía puede perder por tiempo; con la red congelada cada intento de volver tarda unos veinte segundos.
- consecuencia: el servidor nuevo desconecta a un juego anterior cada 45 segundos, así que se actualizan juntos.
- dónde vive: el PR Arclyne/bastion#133, fusionado el 2027-01-02 (commit de la rama `match-connection-signal`). Detalle en `bastion2.0/context/revision-reconexion/07-lote-5-codigo.md`.

---
tipo: decision
id: D-173a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: cliente
---
# D-173a · El Navigator no guarda referencias al menú abierto
- sobre: D-168a, 9.5.1
- Angel decidió (2026-12-03): se quitan `_shownPrivateRoom` y `_shownMatchSearch` del `Navigator`. El botón «Retar» (panel de amigos y tarjeta de jugador) se conecta con la sala privada al crearlos en `OpenMainMenu`; `OpenMainMenu` devuelve `MainMenuScreen` (registro privado con el menú y la búsqueda) y «Buscar otra» arranca la búsqueda sobre el menú recién abierto.
- porqué: CA2213 marcaba los dos campos como no desechados. Era falso positivo (los desecha `_screenViewModels`), pero señalaba dos cosas reales: los campos seguían apuntando a view models ya desechados después de salir del menú, y el `Navigator` guardaba estado solo para hacer de intermediario.
- descartado: apagar CA2213 en `Navigator.cs` (clase grande que crea muchos desechables; ahí la regla sí cuida cosas).
- código: `Navigator.cs`. Compila sin errores, quedan 9 avisos (CA2213 5 y CA1001 2 en pruebas, IDE0017 2) y pasan las 2,317 pruebas. No se abrió el juego: falta probar «Retar» desde amigos y desde la tarjeta, y «Buscar otra» al terminar una partida.
- dónde vive: rama local `qodana-recommended-profile`, commit f881678 sin push.

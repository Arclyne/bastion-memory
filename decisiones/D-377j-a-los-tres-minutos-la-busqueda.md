---
tipo: decision
id: D-377j
fecha: 2027-01-01
autor: jose
estado: vigente
tema: interfaz
---
# D-377j · A los tres minutos la búsqueda avisa que está tardando
- Jose aprobó la opción A del lote 8 de «Buscar partida» con su propio texto (2027-01-01): a los tres minutos sin rival, el renglón gris del panel dice «Lo sentimos, parece que está tomando más tiempo encontrar una partida.».
- porqué: el panel se veía igual a los diez segundos que a los diez minutos, y CU-09 (FA-06) pide avisar.
- diferencia con el caso de uso: FA-06 también pide proponer otro modo; el texto de Jose solo avisa. Hay que ajustar ese documento con Angel.
- tres minutos: para entonces el servidor ya acepta hasta 400 puntos de elo de diferencia. El caso de uso no da un número.
- el modo y el reloj elegidos se siguen viendo en la tarjeta del menú. El panel ahora crece con su contenido, porque el texto ocupa dos renglones.
- descartado: dejarlo como estaba (B) y decir cuántos buscan en cada modo (C).
- visto en el juego en español y en inglés, también en la ventana mínima.
- dónde vive: el PR Arclyne/bastion#129, fusionado el 2027-01-02 (rama `match-search-slow-notice`). Detalle en `bastion2.0/context/revision-buscar-partida/10-lote-8-codigo.md`.

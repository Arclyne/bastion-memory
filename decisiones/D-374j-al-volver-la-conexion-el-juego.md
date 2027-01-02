---
tipo: decision
id: D-374j
fecha: 2027-01-01
autor: jose
estado: vigente
tema: red
---
# D-374j · Al volver la conexión el juego se pone de acuerdo con el servidor
- Jose aprobó el lote 5 de «Buscar partida» (2027-01-01): cuando regresa el canal de avisos, el juego quita del servidor la búsqueda que se interrumpió, o renueva la que sigue en pantalla, y el menú vuelve a preguntar si hay una partida en curso.
- porqué: en un corte que el servidor no nota, la búsqueda seguía viva sin verse; el jugador leía «Estás buscando partida» o le empezaba una clasificatoria sin enterarse.
- descartado: que lo hiciera el servidor al ver un canal nuevo (ver la decisión del lote 4).
- visto en el juego: después de un corte se puede abrir una sala; otro jugador ya no encuentra esa búsqueda; si la encontró durante el corte, sale «Volver a la partida» sin el aviso de búsqueda cancelada.
- límites: si las tres peticiones de quitarla fallan con la conexión ya de vuelta, no insiste hasta otro corte; el aviso de cancelada puede acompañar hasta 30 segundos a «Volver a la partida».
- dónde vive: el PR Arclyne/bastion#129, fusionado el 2027-01-02 (rama `match-search-reconnection`). Detalle en `bastion2.0/context/revision-buscar-partida/07-lote-5-codigo.md`.

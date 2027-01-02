---
tipo: decision
id: D-381j
fecha: 2027-01-01
autor: jose
estado: vigente
tema: red
---
# D-381j · Tras una respuesta perdida el juego pregunta por su sala
- Jose aprobó el lote 4 (2027-01-01): si se pierde la respuesta de crear, entrar, marcar listo, cambiar ajustes, expulsar o retar, el juego le pide al servidor su sala y muestra la de verdad. Solo sale el error si el cambio no se hizo.
- porqué: el servidor sentaba al jugador en una sala que su pantalla no mostraba, y no tenía cómo salir.
- al volver la conexión pregunta solo el equipo que podía tener una sala. Otro con la misma cuenta, parado en el menú, ya no se la quita.
- visto en el juego al crear, entrar y marcar listo.
- dónde vive: el PR Arclyne/bastion#130, fusionado el 2027-01-02 (rama `private-rooms`, commit del lote 4). Detalle en `bastion2.0/context/revision-salas/06-lote-4-codigo.md`.

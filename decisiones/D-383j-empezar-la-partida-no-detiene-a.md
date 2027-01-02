---
tipo: decision
id: D-383j
fecha: 2027-01-01
autor: jose
estado: vigente
tema: servidor
---
# D-383j · Empezar la partida no detiene a las demás salas
- Jose aprobó el lote 6 (2027-01-01): la sala se marca como «empezando», la partida se guarda fuera del candado de las salas y después se quita la sala. Mientras empieza, nadie la puede cambiar.
- antes de guardar, el servidor revisa que todos tengan conexión y ninguna otra partida sin terminar.
- si la base guardó la partida pero se perdió la respuesta, el servidor la encuentra y la anuncia en vez de avisar un error.
- porqué: con la base lenta nadie podía crear, entrar ni salir de ninguna sala, y una respuesta perdida dejaba la sala trabada.
- pruebas con base real (LocalDB temporal, ya borrada): pasan las 45 de persistencia, las 3 de partidas completas y seis comprobaciones de las salas que no están en el proyecto.
- dónde vive: el PR Arclyne/bastion#130, fusionado el 2027-01-02 (rama `private-rooms`, commit del lote 6). Detalle en `bastion2.0/context/revision-salas/08-lote-6-codigo.md`.

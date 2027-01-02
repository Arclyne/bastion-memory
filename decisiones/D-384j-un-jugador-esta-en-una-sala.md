---
tipo: decision
id: D-384j
fecha: 2027-01-01
autor: jose
estado: vigente
tema: servidor
---
# D-384j · Un jugador está en una sala o en la cola pero no en las dos
- Jose aprobó el lote 7 (2027-01-01): después de sentar al jugador, el servidor revisa otra vez si está buscando o perdió la conexión; si es así, libera la plaza. La búsqueda ya hacía lo mismo de su lado.
- si el amigo no puede recibir el reto, se cierra la sala que se abrió para retarlo.
- si los ajustes no se pueden guardar, vuelven los anteriores y los demás los ven.
- porqué: cada lado revisaba solo lo suyo y en momentos distintos.
- comprobado contra el servidor: 600 intentos de estar en los dos lugares a la vez, y ninguno lo logró.
- dónde vive: el PR Arclyne/bastion#130, fusionado el 2027-01-02 (rama `private-rooms`, commit del lote 7). Detalle en `bastion2.0/context/revision-salas/09-lote-7-codigo.md`.

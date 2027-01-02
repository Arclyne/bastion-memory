---
tipo: decision
id: D-378j
fecha: 2027-01-01
autor: jose
estado: vigente
tema: interfaz
---
# D-378j · En las salas Enter contesta y cancelar espera al servidor
- Jose aprobó el lote 1 de las salas privadas (2027-01-01).
- Enter presiona el botón principal de los ajustes, de «Unirse con código» y de «¿Expulsar a…?». Mientras el servidor contesta, «Cancelar» y Escape no hacen nada.
- «Estoy listo» y los retos no aceptan otro clic durante medio segundo después de cambiar.
- del texto pegado se toma solo el código, aunque traiga otras palabras.
- porqué: un doble clic ponía y quitaba la marca, y una sala podía abrirse después de haberla cancelado.
- visto en el juego.
- dónde vive: el PR Arclyne/bastion#130, fusionado el 2027-01-02 (rama `private-rooms`, commit del lote 1). Detalle en `bastion2.0/context/revision-salas/03-lote-1-codigo.md`.

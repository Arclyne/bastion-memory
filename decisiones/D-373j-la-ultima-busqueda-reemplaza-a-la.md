---
tipo: decision
id: D-373j
fecha: 2027-01-01
autor: jose
estado: vigente
tema: reglas
---
# D-373j · La última búsqueda reemplaza a la anterior
- Jose aprobó el lote 4 de «Buscar partida» (2027-01-01), que trae tres reglas del servidor:
  - la última elección de modo y reloj reemplaza a la anterior; repetir la misma conserva el tiempo de espera y cuenta como «Sigo aquí».
  - después de entrar a la cola, el servidor revisa otra vez que el jugador siga conectado, sin partida abierta y fuera de una sala; si no, lo saca y la petición falla.
  - con la misma cuenta en dos equipos, solo el que tiene la búsqueda puede cancelarla o contestar «Sigo aquí».
- porqué: una búsqueda que el servidor no sabía terminada hacía que la nueva se ignorara sin aviso, y podía tocar una clasificatoria de un modo que nadie eligió.
- descartado: que el servidor borrara la búsqueda al ver un canal nuevo; Fable encontró que también podía borrar la que acababa de empezar.
- dónde vive: el PR Arclyne/bastion#129, fusionado el 2027-01-02 (rama `match-search-latest-choice`). Detalle en `bastion2.0/context/revision-buscar-partida/06-lote-4-codigo.md`.

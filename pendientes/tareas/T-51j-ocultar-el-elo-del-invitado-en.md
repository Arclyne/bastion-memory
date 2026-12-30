---
tipo: tarea
id: T-51j
fecha: 2026-11-30
autor: jose
estado: pendiente
grupo: interfaz
---
# T-51j · Ocultar el Elo del invitado en el VS y el panel de jugadores
- porqué: un invitado no tiene `ModeStatistic`, así que el VS y el panel de jugadores le muestran el Elo por defecto (1000). Ocultarlo exige un dato nuevo en `MATCH_FOUND` (C-5 de la propuesta del CU-03).
- avance (2026-12-30, cotejado leyendo el código): resuelta en el código del PR Arclyne/bastion#124, sin fusionar; borrar esta tarea cuando se fusione.
- hecho cuando: el VS y el panel de jugadores no muestran Elo para un invitado.
- bloqueada por: T-48j.

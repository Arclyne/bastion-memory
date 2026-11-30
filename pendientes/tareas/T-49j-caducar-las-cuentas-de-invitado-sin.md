---
tipo: tarea
id: T-49j
fecha: 2026-11-30
autor: jose
estado: pendiente
grupo: construir
---
# T-49j · Caducar las cuentas de invitado sin actividad
- porqué: con D-132j cada entrada crea una cuenta nueva, y las cuentas de invitado crecen sin límite (CU-03 RN-09).
- hecho cuando: una cuenta de invitado sin actividad durante un periodo acordado se marca como caducada, sin perder las partidas de sus rivales.
- bloqueada por: T-48j, y por decidir el periodo y qué significa «caducada» en `AccountStatus`.

---
tipo: tarea
id: T-288j
fecha: 2027-01-02
autor: jose
estado: pendiente
grupo: construir
---
# T-288j · Mirar los nueve casos sueltos que dejó la revisión del estándar
No son faltas al estándar, pero algunos pueden esconder un error. El detalle está en [[faltas-al-estandar]], sección «Casos sueltos que vale la pena mirar».
- los que conviene ver primero: `RoomKeeper.SaveSettingsOrRestore` pierde la falla original de la base si tampoco puede regresar las opciones; `_ = RefreshMatch();` en `MatchConnectionViewModel` no espera la tarea; y `EndRestrictedVerification` da el texto de cuenta bloqueada a cualquier motivo que no conozca.
- desde el 2027-01-02 son 15: los últimos 13 commits dejaron seis más. El primero es que `MatchAbandonmentViewModel.EndSession` registra una salida que el jugador no pidió.
- hecho cuando: cada uno está corregido, o José dice por qué se queda.
- bloqueada por: nada.

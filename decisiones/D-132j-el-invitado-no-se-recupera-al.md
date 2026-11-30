---
tipo: decision
id: D-132j
fecha: 2026-11-30
autor: jose
estado: vigente
tema: construir
---
# D-132j · El invitado no se recupera al volver a abrir el juego
- Jose decidió (2026-11-30, D-G2 de la propuesta del CU-03):
  - Cada «Jugar como invitado» crea una cuenta de invitado nueva, con el número siguiente.
  - El token vive solo en la memoria del cliente. Ante un corte de red, la reconexión del CU-19 funciona igual. Si el juego se cierra, la cuenta queda sin uso, y su partida se cierra como la de cualquiera, por reloj o por desconexión.
  - No se hacen `GUEST_SESSION_RESUME` ni los FA-01, FA-05 y FA-06 del CU-03. Acota CU-03 RN-04.
- porqué: no queda credencial guardada que robar, y es lo que José describió. La recuperación se puede agregar después (T-50j).
- Claude eligió (sin aprobar):
  - El aviso de entrada (RN-01) dice que la cuenta dura hasta salir o cerrar el juego, y que sus partidas no cuentan para el ranking.
  - «Salir» avisa que la cuenta se pierde.
- descartado: guardar una llave en el dispositivo cifrada con DPAPI (`ProtectedData`, solo Windows; Microsoft, 2026, *How to use data protection*).
- dónde vive: PR Arclyne/bastion#51, rama `guest-account`, commit `f412b43`, sin fusionar. No hay recuperación: «Salir» cierra la sesión del invitado (lote 7).

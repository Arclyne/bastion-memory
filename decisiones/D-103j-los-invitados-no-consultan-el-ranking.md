---
tipo: decision
id: D-103j
fecha: 2026-11-28
autor: jose
estado: vigente
tema: seguridad
---
# D-103j · Los invitados no consultan el ranking
- Jose decidió (2026-11-27):
  - El servidor rechaza a un invitado que pide el ranking (CU-25 FA-07). `ISessionVerifier.VerifyRegisteredIdentity` lanza `GuestAccountException`, y el contrato responde `LeaderboardRejectedFault` con el motivo de cuenta de invitado.
  - (2026-11-28) Se queda `Account.CreateGuest`, que las pruebas usan para armar ese caso.
- porqué: hoy ningún invitado puede tener sesión, porque CU-03 no existe. Es una defensa, lista para cuando exista.
- descartado: dejar el rechazo solo en el cliente.
- dónde vive: PR Arclyne/bastion#43.

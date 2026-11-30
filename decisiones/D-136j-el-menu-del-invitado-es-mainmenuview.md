---
tipo: decision
id: D-136j
fecha: 2026-11-30
autor: jose
estado: vigente
tema: interfaz
---
# D-136j · El menú del invitado es MainMenuView con sus propios controles
- Jose decidió (2026-11-30, D-G6 de la propuesta del CU-03):
  - El constructor de `MainMenuView` se parte en `AddSharedControls`, `AddRegisteredControls` y `AddGuestControls`.
  - Para el invitado:
    - se ven el chip sin clic con la marca «Invitado» (RN-01), «Unirse con código», el panel de la sala, «Cómo jugar» y una píldora «Salir» con su diálogo;
    - se ocultan Ranking, Chat, Amigos, Ajustes, «Buscar partida» y «Crear sala».
  - `Navigator.OpenMainMenu` no carga amigos, solicitudes ni conversaciones cuando la sesión es de invitado.
  - `MatchEndViewModel.CanSearchAgain` esconde «Buscar otra» al invitado.
- porqué: el panel de la sala vive dentro de `MainMenuView`, y separar el menú obligaría a duplicar la maquetación o a sacarla a clases compartidas (estándar 4.4.1).
- Claude eligió (sin aprobar): el invitado conserva el idioma que tenía el cliente, sin `ApplyPreferredLanguage`. Su `PreferredLanguage` en la base queda en `en` y no se usa.
- descartado: una `GuestMenuView` aparte.
- dónde vive: PR Arclyne/bastion#51, rama `guest-account`, commit `f412b43`, sin fusionar. `MainMenuView` con `AddSharedControls`, `AddGuestControls`, `AddRegisteredControls` y `AddSharedOverlays`.

---
tipo: decision
id: D-163a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: revision
reglas: E-07
---
# D-163a · Se quitan las bolsas de dependencias del servidor
- sobre: D-161a, D-044j, D-162a
- Angel decidió (2026-12-03): los servicios del servidor reciben cada dependencia directo en su constructor. Se borran los 9 records que solo agrupaban dependencias, con su registro en `ServiceRegistration`: `MatchMoveFollowUp`, `MatchDrawFollowUp`, `MatchConnectionFollowUp`, `MatchAbandonmentFollowUp`, `RoomInvitationDesk`, `PrivateChatChannel`, `RegistrationGenerators`, `AccountSecurity` (Application) y `SanctionFollowUp` (Host).
- porqué: el profesor observó que el código está demasiado granular. Esas bolsas existían solo para que el constructor no pasara de 3 parámetros (E-07 antes de D-161a, patrón de D-044j). Además `AccountSecurity` les daba a `PasswordChangeService` y `TwoFactorSettingsService` una dependencia que no usaban; ahora cada uno pide solo las 2 que usa.
- Claude eligió (sin aprobar): poner las dependencias que venían en la bolsa al final del constructor (en `AccountRegistrationService` y `ReportService`, antes del último parámetro original, para conservar el orden que tenían); no mover `FriendInvitationService` a `PrivateRoomService` aunque `RoomInvitationDesk` traía justo sus 3 dependencias.
- descartado: quitar en el mismo cambio las 10 bolsas del cliente (`LoginServices`, `MainMenuServices`, `LocalServiceSet`, etc.), que arma el `Navigator` a mano; van en un cambio aparte.
- dónde vive: PR Arclyne/bastion#64 (rama `remove-dependency-bags`), fusionado en main ea9bc04 el 2026-12-03. Compila sin errores; pasan las 2,313 pruebas (533 de dominio, 775 de servidor y 1,005 de cliente), en la nube y las 775 del servidor también en el Mac. Las dependencias que el Host registra son las mismas que antes. No se abrió el juego.

---
tipo: decision
id: D-244a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: revision
---
# D-244a · Las búsquedas de jugadores y el sorteo de códigos de amigo van en PlayerDirectory
- sobre: revisión de clases que hacen poco, `Bastion.Server.Application/Friends`, CU-08, CU-09, CU-10
- Angel decidió (2026-12-04): `FriendCodeDraw.DrawFreeCode`, `FriendCodeLookup.FindPlayer` y `PlayerSearch.FindByCodeOrNickname` pasan a ser `DrawFreeFriendCode`, `FindByFriendCode` y `FindByCodeOrNickname` de una sola clase estática, `PlayerDirectory`. Se borran las tres clases; `TakenWhileSavingMessage` pasa a `PlayerDirectory.FriendCodeTakenWhileSavingMessage`. `TestFriendCodeDraw` y `TestPlayerSearch` se unen en `TestPlayerDirectory` (7 pruebas).
- porqué: Angel vio que una clase con un solo método se siente como una función suelta y mal diseño. Las tres reciben `IAccountRepository` y responden quién tiene un código de amigo o un apodo, así que juntas forman una clase con un tema. Copiar el sorteo en `AccountRegistrationService` y `GuestEntryService`, o meterlo en el adaptador `FriendCodeGenerator`, se descartó porque duplica la regla de los intentos o la saca de Application.
- reemplaza: la parte de D-242a que dejaba `FriendCodeLookup`, `FriendCodeDraw` y `PlayerSearch`.
- dónde vive: rama `player-directory` sobre main 9ac7f47, commit 16be128 en el Mac (01e22e5 en la nube, mismo cambio), fusionado en main con el PR #85 (2026-12-04, 6a82b78). Compila con 0 avisos y pasan 555 pruebas del dominio, 779 del servidor y 1,025 del cliente.

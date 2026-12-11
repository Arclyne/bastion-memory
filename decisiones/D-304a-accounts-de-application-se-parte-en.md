---
tipo: decision
id: D-304a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: arquitectura
---
# D-304a · Accounts de Application se parte en Login, TwoFactor, Passwords y Guests
- sobre: `Bastion.Server.Application/Accounts` (33 archivos); aplica D-251a; SAD §4.1, E-55, E-58
- Angel decidió (2026-12-10): ordenar Application por partes, empezando por Accounts, por subfunción y no por tipo de archivo (eligió la opción frente a `Enums/`, `Exceptions/` y a dejarlo igual). Quedan `Login` (4), `TwoFactor` (12), `Passwords` (5) y `Guests` (3); en la raíz, lo que usan varias subfunciones o código de fuera (9): `IAccountRepository`, `IVerificationCodeRepository`, `PlayerIdentity`, `SessionAttempt`, `LoggedInPlayer`, `AccountRestriction(+Exception)`, `AccountUniqueField`, `DuplicateAccountFieldException`.
- porqué: cada carpeta queda de 3 a 12 archivos con su `*Service` a la vista y el enum junto a su excepción; por tipo, «cambiar contraseña» quedaría en 4 carpetas con un `using` cada una. Las dependencias van en un solo sentido (Login usa TwoFactor, nunca al revés). `Passwords` y no `PasswordChange` porque el namespace chocaría con el record `PasswordChange`. Fable (asesor) coincidió.
- Claude eligió (sin aprobar): la regla para el resto de Application: se parte una carpeta solo si pasa de ~20 archivos y salen al menos dos subfunciones de 3 o más archivos con dependencias en un solo sentido. Con ella siguen Friends (Requests, List, Presence, Search) y en Rooms solo `Invitations`; Chat, Matchmaking y Profiles se quedan. Las pruebas de `Application.Tests/Accounts` no se mueven (igual que en Matches).
- descartado: `Accounts/Enums`, `Accounts/Exceptions` (argumento a favor: es predecible sin conocer el dominio; en contra: separa pares como `PasswordChangeRejection` y `PasswordChangeRejectedException` y contradice D-251a); dejarlo igual.
- dónde vive: parche `partir-accounts/partir-accounts.patch` de la carpeta del proyecto, sobre main 7d6e112: 24 archivos movidos y `using` ajustados en 16 (Host, Integration.Tests y pruebas de Application y Host); el cliente no cambia aunque tiene tipos con los mismos nombres. En la nube compila sin avisos nuevos y pasan Application.Tests 811, Host.Tests 857, Adapters.Tests 28, Persistence.Tests 29 e Integration.Tests 3. Sin commit. En el Mac: rama `split-accounts-folder` sobre 7d6e112, cambios en el índice; compila y pasan Application.Tests 811 y Host.Tests 857.

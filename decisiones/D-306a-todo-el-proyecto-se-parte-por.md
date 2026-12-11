---
tipo: decision
id: D-306a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: arquitectura
---
# D-306a · Todo el proyecto se parte por subfunción con la regla de D-304a
- sobre: todos los proyectos salvo Bastion.Server.Application (ya en D-304a y D-305a); aplica D-251a; SAD §4.1, E-55, E-58
- Angel decidió (2026-12-10): aplicar la misma regla a todo el proyecto, con Fable como asesor. Se partieron las carpetas de más de 20 archivos con al menos dos subfunciones de 3 o más:
  - `Domain/Matches`: `Boards`, `Moves`, `Walls`, `Draws`, `HeadToHead`; en la raíz `Match`, `Participation` y lo que comparten.
  - `Contracts/Accounts`: `Login`, `TwoFactor`, `Settings` (una por interfaz de servicio: `IAccountService`, `ITwoFactorService`, `IAccountSettingsService`, que además cierra sesión, por eso `Settings` y no `Passwords`).
  - `Contracts/Notifications` y `Client.Networking/Notifications`: `Matches`, `Matchmaking`, `Rooms`, `Friends`, `Chat` (los mismos nombres en los dos, para seguir el aviso → EventArgs); en la raíz la base `Notification`, el callback y la sanción.
  - `Client.Networking/Accounts`: `Login`, `TwoFactor`, `Settings`. `Client.Networking/Matches`: `Moves`, `Draws`, `Connection`, `Closure`.
  - `Client/Screens/Matches`: `Abandonment`, `Connection`, `Draws`, `Closure`, `Walls`, `Versus`. `MainMenu/Chat`: `LobbyChat`, `PrivateChat`. `MainMenu/Friends`: `Search`, `Requests`, `Roster`. `MainMenu/Rooms`: `Invitations`, `Settings`.
- porqué: el de D-304a; los nombres repiten los de Application para que una funcionalidad se siga igual por todas las capas. `Boards` y no `Board` (choca con el tipo).
- Claude eligió (sin aprobar): los grupos de cada carpeta. Fable recomendó no tocar `Client/Theme` (cualquier corte sería por tipo), la raíz de `Client/Screens` (es lo compartido), `Persistence/Configurations` (20, catálogo uno por entidad) ni las carpetas `Fakes` de las pruebas; y que las pruebas no copien las subcarpetas. Los contratos WCF no fijan `Namespace`, así que su namespace XML cambia: cliente y servidor se despliegan juntos.
- descartado: subcarpetas por tipo (D-251a); partir carpetas de 18 a 20 (Contracts/Matches, Domain/Accounts, Networking/Rooms).
- dónde vive: encima de D-305a: 190 archivos movidos y 179 con `using` ajustados. En la nube compila sin avisos nuevos (con IDE0005 también en pruebas) y pasan las 4,278 pruebas de los 9 proyectos. Sin commit. En el Mac: rama split-accounts-folder, cambios en el índice; compila sin avisos (también con IDE0005) y pasan Client.Tests 1883, Domain.Tests 652, Contracts.Tests 4, Application.Tests 811 y Host.Tests 857; el árbol del Mac (ac11c47) es idéntico al de la nube. Angel pidió el PR el 2026-12-10 y eligió el de tres commits, uno por decisión (2d726d1 D-304a, c13b3ad D-305a, a212a10 esta): PR Arclyne/bastion#108, rama `split-folders-by-subfeature`, fusionado en main el 2026-12-10. El PR #107 (un commit, 8eac452) quedó cerrado.

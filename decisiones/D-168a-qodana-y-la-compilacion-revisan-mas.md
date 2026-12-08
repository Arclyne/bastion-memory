---
tipo: decision
id: D-168a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
reglas: E-10, E-28, E-30, E-33, E-34, E-36, E-39, E-40, E-41, E-43, E-45, E-50, E-53, E-72, E-73, E-74, E-75, E-76, E-77, E-80, E-84, E-86, E-92, E-01
---
# D-168a · Qodana y la compilación revisan más reglas del estándar
- sobre: D-167a, T-82a
- Angel decidió (2026-12-03): activar en `.editorconfig` las reglas de Roslyn y ReSharper que revisan reglas del estándar, y prohibir con BannedApiAnalyzers (RS0030, `BannedSymbols.txt`) el reloj del sistema (E-84) y `Console`/`Debug.Print` (E-86). También que no hay límite de largo de línea (E-39): se quitó `max_line_length = 120`.
- Angel decidió (2026-12-03): IDE0010 e IDE0072 se quedan, y un `switch` que no puede nombrar todos los miembros se arregla en el diseño: cada operación devuelve un tipo que solo tiene los valores que pueden pasar ahí (ejemplo del rechazo del segundo factor). Así la compilación avisa cuando crece un enum y el `default` de E-45 queda como red para números inválidos.
- porqué: que Rider, la compilación y Qodana marquen solos lo que hoy solo se revisa a ojo.
- Claude eligió (sin aprobar): sacar dos reglas de la lista aprobada porque contradicen al estándar: IDE0025 (marcaría `Members => _members`, que permiten D-034j y D-040j), CA1032 (pide los tres constructores; E-79 dice que una excepción con datos declara solo los que los reciben). (viola E-45) y `MatchEndText` manda `StillPlaying` a `default`.
- cómo quedó el código (Claude, misma rama):
  - Inicio de sesión con su propio rechazo: contrato `LoginCodeRejectionReason` y `LoginCodeRejectedFault` en `IAccountService.CompleteLogIn`; en el servidor el verificador lanza `AuthenticatorCodeRejectedException` (código mal, ya usado, intentos agotados) y Ajustes lanza `TwoFactorRejectedException` solo con contraseña mal, ya activado o ya desactivado; en el cliente `LoginCodeRejectedException`. `ITwoFactorService` sigue con `TwoFactorRejectedFault` y sus siete razones. Se quitó el caso de invitado de la pantalla del código: un invitado no llega a `CompleteLogIn`.
  - Historial con `HistoryResult` (ganó, perdió, tablas) en lugar de `StandingResult`, que traía `StillPlaying`.
  - El valor cero `None` se nombra en la sección del `default` (defectos de enlace y de foto, rechazos de muro y de tablas en `MatchTranslator` y `WallRejectionText`), igual que `StillPlaying` en `MatchEndText.DescribeFinalResult`, que ya lo descarta antes.
  - Dos fallas de E-45 corregidas: `MatchDrawViewModel.ReceiveRefusal` mandaba `NotTwoPlayers` al `default`, y `MatchEndText.DescribeTitle` devolvía un título desde el `default`.
  - Compila sin errores, IDE0010 ya no avisa y pasan las 2,317 pruebas (533, 775 y 1,009). No se abrió el juego. El contrato cambió: servidor y cliente deben ir juntos.
- descartado: StyleCop para el orden de miembros y un tipo por archivo (su orden no es el de E-56).
- dónde vive: rama local `qodana-recommended-profile` desde main (con el perfil `qodana.recommended`), commit d5368e0 sin push. Quedan 154 avisos en el código actual (IDE0300/0301/0305 110, CA2213 22, IDE0270 15, CA1711 3, IDE0017 2, CA1001 2); las inspecciones de ReSharper (E-01, E-36, E-40, E-43, E-80) solo se verán en Qodana.

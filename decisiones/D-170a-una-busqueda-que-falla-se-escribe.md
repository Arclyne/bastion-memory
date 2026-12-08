---
tipo: decision
id: D-170a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
reglas: E-76, E-75, E-54
---
# D-170a · Una búsqueda que falla se escribe con ?? throw
- sobre: 9.4.2, D-080a, D-042j, D-168a
- Angel decidió (2026-12-03): cuando no hay valor alternativo y el caso nulo es un error, el valor se obtiene con `?? throw` en la misma instrucción que lo asigna o lo devuelve. A la izquierda va una variable, una propiedad o una sola llamada (puede llevar su lambda); una cadena de varias llamadas se guarda antes en su variable (como E-54). Si no cabe, `?? throw` baja a la línea siguiente con sangría. No aplica, y se queda `if (x is null)`: cuando el caso nulo hace algo más que lanzar (sale, salta, crea el valor, escribe en la bitácora o prepara algo), al validar argumentos (`ThrowIfNull`, E-75) y cuando la comprobación no es de nulo (`IsFound`, un `bool`, `TryGet`).
- porqué: el estándar no lo prohibía; E-76 decía que sin alternativa el nulo es un error pero no cómo escribirlo, y D-080a (`if`) y D-042j (`?? throw`) se contradecían: había 15 casos de una forma y 10 de la otra. `throw` se hizo expresión en C# 7.0 para este caso, IDE0270 y ReSharper (JoinNullCheckWithUsage, también en Qodana) lo piden, y así una herramienta cuida que solo haya una forma; la forma con `if` no la puede exigir ninguna. Se evita una variable anulable que solo existe para revisarla. Angel pidió delimitar bien cuándo no aplica.
- reemplaza: lo de D-080a que decía «No se usa `?? throw`» (el resto de D-080a sigue). Confirma D-042j y lo extiende de `return` a la asignación.
- descartado: apagar IDE0270 y quedarse con el `if` (lo propuso primero Claude; Angel pidió no irse por la vía fácil sin analizar el origen).
- código: los 15 avisos IDE0270 cambiados (Board, WaitingRoom ×2, RoomRegistry ×2, FriendListService, ProfilePhotoService, VerificationEmailComposer, AdaptersRegistration, Program, MatchHistoryContractTranslator, FriendRejectionText, RegistrationViewModel, FakeSessionVerifier ×2); `FriendListService` parte su cadena `ListFriends(…).FirstOrDefault(…)`. Compila sin errores, quedan 26 avisos (CA2213 22, IDE0017 2, CA1001 2) y pasan las 2,317 pruebas.
- dónde vive: 9.4.2 en `estandar/texto/seccion-09-manejo-de-errores-y-excepciones.md` y E-76 en `estandar/reglas.md`; el LaTeX y el PDF siguen con el texto viejo. Código en la rama local `qodana-recommended-profile`, sin commit.

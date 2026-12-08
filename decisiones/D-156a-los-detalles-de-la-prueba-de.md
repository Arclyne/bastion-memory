---
tipo: decision
id: D-156a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: reglas
---
# D-156a · Los detalles de la prueba de la clasificatoria se corrigen sin cambiar la base
- Angel decidió (2026-11-30): corregir en un PR los detalles que salieron al probar T-60a; el abandono en Clásico sin motivo ni lugar en `Participation` y la pantalla en inglés de sofia no son errores.
- porqué: en dos jugadores el abandono vive en `Match.EndReason` y `Participation.Result`, y `Participation.EndReason`/`Placement` son solo de Cuatro (esquema, `02_create_tables.sql`); sofia_salto tiene `PreferredLanguage = 'en'` en `03_insert_test_data.sql` y el inicio de sesión aplica el idioma de la cuenta.
- Claude eligió (sin aprobar):
  - La intro nombra el modo real (`PrivateRoomModes.FindMode`) y en Cuatro quita el «VS» y dice «todos contra todos».
  - Quien sale antes de que termine una de Cuatro ve en su tablilla si fue clasificatoria y el elo ya decidido: el aviso de salida lleva `IsRanked` y el `FinalElo` de quien sale (`Match.FindDecidedFinalElo`), sin guardarlo antes del cierre.
  - En el elo por parejas (D-147a), un rival sin lugar todavía pierde contra quien llegó a la meta y le gana a quien abandonó; antes quien llegaba primero perdía contra los que seguían. Fable 5.2 lo detectó como asesor.
  - El aviso de abandonar dice «Ganarás» o «Tu elo se queda en N» cuando no pierde, y «la partida termina» cuando quien sale es uno de los dos últimos.
  - La última elección de búsqueda se guarda por cuenta en `search-<apodo>.txt` (en minúsculas), no en `search.txt` común a todos los clientes de la computadora (corrige D-148a).
- descartado: llenar `Participation.EndReason`/`Placement` en dos jugadores (repite lo que ya dicen `Match.EndReason` y `Result`); guardar el elo de quien sale en el momento (cambia la base y el cierre ya lo calcula).
- dónde vive: PR Arclyne/bastion#58 (rama `ranked-test-fixes`), fusionado en main 5bd8850 el 2026-11-30; pasan las 2,217 pruebas y fusiona sin choques con el #57 (2,241 pruebas juntos).

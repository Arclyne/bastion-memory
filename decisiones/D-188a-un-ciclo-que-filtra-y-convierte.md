---
tipo: decision
id: D-188a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-188a · Un ciclo que filtra y convierte pasa a LINQ salvo que cambie estado
- sobre: 5.3.1, E-54, D-185a, D-018j
- Angel decidió (2026-12-04): de los 4 ciclos que Qodana propone pasar a LINQ en el PR #69, se convierten `PawnMovePolicy.ListDiagonalLandings` (`Where` + `Select`, igual que `WallPolicy`) y `LoginTranslator.CleanClientText` (`Where` + `Take`, igual que `KeepDigits`; se quita el `StringBuilder`). Quedan como ciclo `MatchmakingPool.StartPresenceChecks`, que cambia el estado de cada búsqueda, y `RoomRegistry.AddEndedInvitations`, donde la lambda llevaría una llamada anidada. La sugerencia de ReSharper sigue encendida.
- porqué: filtrar y convertir se lee mejor como consulta. Una consulta se ejecuta tarde y Microsoft pide que no tenga efectos secundarios, así que un cambio de estado dentro de un `Select` quedaría escondido. La 5.3.1 y la E-54 lo dicen ahora.
- descartado: convertir los 4; no convertir ninguno.
- código: compila con 0 avisos y pasan las 2,317 pruebas. `CleanClientText` hace lo mismo que antes: quita los caracteres de control y corta en `maximumLength`.
- dónde vive: rama `qodana-remaining-notes`, commit c0f8564, PR #73.
- ampliada (2026-12-04): Angel aplicó el mismo criterio a los 19 ciclos que el análisis completo de Qodana (main 1ada119) propone pasar a LINQ («Loop can be converted…» 11, «Part of foreach loop…» 5 y «Foreach loop… another 'GetEnumerator'» 3). Se convierten `FriendCodePolicy.Normalize` (`Where` + `Select`, sin `StringBuilder`), `LanguageService.LoadTextDatabase` (`Select`), `LanguageService.ReadKeys` (`Cast` + `Select`) e `InteractiveSkin.IsInteractionCategory` (`Any`, D-026j). Se quedan como ciclo y entran a la línea base los 15 restantes: cambian estado (`MatchmakingPool`, `RoomRegistry`, `SceneModel`, `InteractiveSkin.Attach`, la búsqueda en anchura de `WallPolicy`), llevan llamadas anidadas en la lambda (`EloPolicy`, `MatchViewModel`, `RankedMatchCreator` ×2, `PrivateMatchCreator`, `RankingService`, `PrivateChatService`, `MatchSnapshotTranslator`), `FindBlockedPlayer` de `WallPolicy` (privado; con `FirstOrDefault` el turno 0 se confunde con «nadie») y `FakeAccountRepository` (fake de pruebas). Commit 3500928 en la rama `qodana-full-moderate`; compila con 0 avisos y pasan las 2317 pruebas; no se abrió el juego (falta ver los textos y botones con el cambio de `LanguageService` e `InteractiveSkin`).

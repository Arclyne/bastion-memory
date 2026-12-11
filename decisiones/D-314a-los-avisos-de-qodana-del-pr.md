---
tipo: decision
id: D-314a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: construir
---
# D-314a · Los avisos de Qodana del PR 109 se corrigen sin apagar reglas
- Angel decidió (2026-12-10): subir al PR #109 el arreglo de los 4 avisos nuevos de Qodana. `MatchEndText.DescribeResult` cambia los `if` de Meta y Tiempo agotado por un `switch`. `MatchPlayerViewModel.DescribeDeparture` ya no tiene un caso por omisión que repite «salió»: cubre los 6 motivos y uno desconocido lanza `ArgumentOutOfRangeException`. `ScrollBarSkin` quita un cast innecesario (`ThumbInstance` ya es `ButtonVisual`) y usa `?.` para pintar las flechas.
- porqué: un motivo nuevo de `EndedMatchReason` debe fallar a la vista en lugar de mostrar «salió» sin que nadie lo note. Los otros tres avisos se corrigen porque el código queda más simple sin cambiar lo que hace.
- Claude eligió (sin aprobar): lanzar la excepción en lugar de borrar los casos explícitos y dejar solo el de por omisión.
- descartado: apagar las inspecciones o borrar los casos explícitos.
- dónde vive: rama `fix/full-playtest-findings`, commits e27e899 y c82cb54 (este último deja `ButtonVisual` explícito porque `.editorconfig` pide tipo explícito fuera de los casos evidentes), PR Arclyne/bastion#109 fusionado a main el 2026-12-10 (225cbcd) con e27e899; c82cb54 llegó después de la fusión y pasa al segundo PR (Arclyne/bastion#110, fusionado a main el 2026-12-10, 59e9a42), junto con un arreglo de IDE0072 en `MatchEndText.DescribeResult`: el `switch` nombra los 6 motivos y el nulo, y un motivo desconocido lanza `ArgumentOutOfRangeException`. Compila sin avisos y pasan las 1,892 pruebas de Client.Tests.

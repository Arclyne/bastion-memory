---
tipo: decision
id: D-310a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: reglas
---
# D-310a · En Cuatro el reloj agotado se muestra como reloj y el aviso de salida se quita solo
- Angel decidió (2026-12-10): «haz todos los arreglos» de la prueba completa ([[T-104a-mostrar-en-cuatro-el-reloj-agotado|T-104a]]): la fila del jugador (`MatchPlayerViewModel.DescribeDeparture`) y la hoja final (`MatchEndText.DescribeResult`) dicen «Sin reloj»/«Out of time» cuando su `EndReason` es `Timeout`; el aviso de arriba dice «Se agotó el reloj de {0}.» y `MatchAbandonmentViewModel` lo quita a los 6 s con un `ITimer` del `TimeProvider`.
- porqué: el servidor ya mandaba el motivo de cada participante; el cliente lo trataba todo como salida.
- Claude eligió (sin aprobar): los 6 s y los textos; pruebas nuevas en TestMatchAbandonmentViewModel, TestMatchViewModel y TestMatchEndText.
- descartado: dejar el aviso hasta la siguiente jugada.
- dónde vive: rama `fix/full-playtest-findings` (encima de main 85211ed), commit 3b92a82, PR Arclyne/bastion#109 fusionado a main el 2026-12-10 (225cbcd); compila y pasan las 1,892 pruebas de Client.Tests; revisado en el juego en la nube; probado con pruebas unitarias (no se repitió una partida de Cuatro en el juego).

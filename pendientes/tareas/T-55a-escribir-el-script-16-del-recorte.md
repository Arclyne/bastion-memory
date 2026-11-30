---
tipo: tarea
id: T-55a
fecha: 2026-11-30
autor: angel
estado: pendiente
grupo: construir
---
# T-55a · Escribir el script 16 del recorte de la base de datos
- hecho cuando: existe `database/16_remove_out_of_scope.sql`, re-ejecutable como el 11, que aplica D-139a y D-140a (suelta DEFAULT, CHECK, FK e índices antes de cada `DROP COLUMN`, borra antes las filas de prueba con valores que desaparecen), corre limpio dos veces sobre una base con 01 a 15, y se ajustaron SAD R-09, `diseno/modelo-datos.md` y `diseno/arquitectura.md`.
- avance (2026-11-30): Claude escribió `database/16_remove_out_of_scope.sql` y quitó `VerificationPurpose.EmailChange` y `MessageChannel.Spectators`, `Room` y `Global` del dominio, sobre main cfc35ae: PR Arclyne/bastion#52, rama `remove-out-of-scope`, commit `3ae1674`, fusionado en main a29e21b el 2026-11-30. No se compiló ni se corrió el script: el contenedor no tiene .NET ni SQL Server. Falta: compilar y probar, correr el 16 dos veces sobre una base con 01 a 15, y ajustar SAD R-09 (`Arclyne/bastion_game_sad`, ahora sin `ModerationLog`, que usa CU-27).
- probado (2026-11-30, Angel en su base `bastion-sql`, con el comando de D-141a): corrió 13, 14 y el 16 dos veces sin error; 16.1 y 16.2 vacías, 16.3 solo FRIENDS (10) y MATCH (5). Falta compilar, abrir el juego y mandar un mensaje de partida y uno privado, y ajustar SAD R-09.
- bloqueada por: el script 15 del hilo de CU-27 se llama `15_report_players.sql`; el 16 va después.

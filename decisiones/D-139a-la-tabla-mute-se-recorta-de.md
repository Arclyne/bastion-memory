---
tipo: decision
id: D-139a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: alcance
---
# D-139a · La tabla Mute se recorta de la base de datos
- Angel decidió (2026-11-30): se quita la tabla `Mute` y su procedimiento `usp_Mute_Delete` (`database/02_create_tables.sql`), con sus filas de prueba de `03`. Es el silencio personal de un jugador a otro (DES-10), fuera del alcance por [[D-119a-la-pantalla-de-ajustes-queda-solo|D-119a]]; ninguna parte del código la usa (main cfc35ae).
- porqué: sobra. El silencio como sanción leve tras un reporte no vive ahí, sino en `Sanction` con alcance `CHAT` (`ChatModerator.FindMuteStatus`), que se queda.
- Claude eligió (sin aprobar): hacerlo con un script nuevo re-ejecutable `database/16_remove_out_of_scope.sql` (el 15 es de CU-27), sin editar `02` ni `03`. El resto del plan de recorte (Block, Appeal, columnas sin uso) espera la aprobación de Angel.
- descartado: conservar `Mute` como pide SAD R-09; habrá que ajustar R-09.
- dónde vive: PR Arclyne/bastion#52 (`database/16_remove_out_of_scope.sql`), fusionado en main a29e21b. Plan en el archivo del proyecto `plan-bd/recorte-base-de-datos.md`. José no lo ha visto.

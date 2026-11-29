---
tipo: tarea
id: T-32a
fecha: 2026-11-29
autor: angel
estado: pendiente
grupo: construir
---
# T-32a · Quitar el pendiente de cierre de CU-18 y de la base
- porqué: D-117a quita el estado pendiente de cierre, que piden los requisitos.
- hecho cuando:
  - CU-18 en `requisitos-bastion` ya no pide `PENDIENTE_DE_CIERRE` (EX-01 paso 4, RN-11, POST-06) y describe el reintento en memoria; José está de acuerdo;
  - un script `11_…sql` quita `PENDING_CLOSE` de `CK_Match_Status` y de `CK_Match` (las partidas con ese estado no existen, pero el script lo comprueba);
  - `MatchStatus.PendingClose` se quita del código.
- avance (2026-11-29): el script 11 y quitar `MatchStatus.PendingClose` están en main (PR Arclyne/bastion#46, c040561); el 11 se corrió en la base local de Angel. Los requisitos están en el PR Arclyne/requisitos-bastion#9 (REQ D-30; CU-18, CU-15, CU-16, CU-26 sin su antiguo FA-04, DES-08 sin FA-07, DES-12, modelo de datos y `crud.tex`); el PDF no se compiló. Se termina al fusionar el PR de requisitos.
- bloqueada por: nada; José está de acuerdo (Angel, 2026-11-29).

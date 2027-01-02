---
tipo: tarea
id: T-282j
fecha: 2026-12-31
autor: jose
estado: pendiente
grupo: probar
---
# T-282j · Correr las pruebas con base real antes de unir cambios del servidor
- porqué: 48 pruebas piden Docker y GitHub no las corre. El 2026-12-31 Claude las corrió en una instancia temporal de LocalDB y tres llevaban días rotas: `MatchFlowServer` no daba cuatro piezas que el servidor ya pedía. El arreglo está en el PR Arclyne/bastion#128, fusionado el 2027-01-02.
- cómo: `bastion2.0/context/revision-general/01-revision-de-todo.md`.
- hecho cuando: GitHub las corre en cada PR, o el equipo decide quién las corre y cuándo.
- bloqueada por: nada.

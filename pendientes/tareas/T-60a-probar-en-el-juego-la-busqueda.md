---
tipo: tarea
id: T-60a
fecha: 2026-11-30
autor: angel
estado: pendiente
grupo: probar
---
# T-60a · Probar en el juego la búsqueda por modo y reloj
- hecho cuando:
  - la hoja de «Buscar partida» cabe en pantalla, preselecciona la última elección después de cerrar y abrir el cliente, y Esc la cierra;
  - dos clientes en rápida con el mismo reloj se emparejan, y con relojes distintos no;
  - cuatro clientes en el modo de cuatro se emparejan y al terminar cambian los cuatro elos (D-147a) y se llena la pestaña Cuatro del ranking;
  - quien termina primero en cuatro busca otra partida antes de que cierre la primera y conserva los dos cambios de elo (D-148a).
- avance (2026-11-30, main f7aa741): la hoja muestra los tres modos y los tres relojes; con Clásico 3, Clásico 5 y Rápida 3 en cola nadie se emparejó, y Clásico 3 con Clásico 3 se emparejó al momento (partida 9009: sofia +15, pedro −15). Cuatro esperó a los cuatro y al terminar cambiaron los cuatro elos como dice D-147a (partida 9010: +16, +5, −6, −15); `ModeStatistic` suma bien. Hallazgos: corregidos o descartados en D-156a. Sin probar: que cabe en pantalla en otros tamaños, Esc, la preselección tras cerrar el cliente, Rápida con el mismo reloj, la pestaña Cuatro del ranking y D-148a.
- avance (2026-11-30 noche): los detalles que salieron se corrigieron en el PR Arclyne/bastion#58 (D-156a, en main 5bd8850); su prueba es T-69a. Siguen sin probar los puntos de arriba.

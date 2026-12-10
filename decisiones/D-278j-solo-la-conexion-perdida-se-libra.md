---
tipo: decision
id: D-278j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: reglas
---
# D-278j · Solo la conexión perdida se libra del castigo; el abandono decidido se castiga completo
- sobre: [[T-96j-decidir-la-partida-cuando-un-jugador|T-96j]], [[CU-17-abandonar-partida|CU-17]], [[CU-19-reconectar-partida|CU-19]]; propuesta en `bastion2.0/context/revision-desconexion/propuesta-desconexion.md`.
- José decidió (2026-12-09, al revisar la propuesta de desconexión): si el jugador decidió abandonar, se castiga como se debe: derrota que cuenta, pierde elo y suma en sus estadísticas (también el contador de abandonos). Los ajustes de la propuesta (tablas sin jugadas, camino más corto, sin elo) valen solo cuando no hubo decisión de abandonar y simplemente se perdió la conexión.
- porqué: una caída no es culpa del jugador, pero irse a propósito sí; la regla nueva no debe servir para salir de una partida perdida sin pagar.
- Claude eligió (sin aprobar):
  - cuentan como abandono decidido: el botón «Abandonar» confirmado, cerrar la ventana del juego en plena partida y confirmar (lo pide el disparador de CU-17 y su FA-02; hoy el juego se cierra sin preguntar) y la sanción que saca de la partida;
  - cuenta como conexión perdida todo lo que no deja preguntar: red caída, corte de luz, fallo del juego, cierre por el sistema o terminar el proceso;
  - el cierre se detiene con `ExitingEventArgs.Cancel` de MonoGame (documentado, sin probar todavía en la ventana de DesktopGL) y abre la misma confirmación; va en su propio lote, antes del que quita el elo a la conexión perdida.
- se deja igual: el reloj que se agota durante la espera sigue siendo derrota por tiempo con elo.
- descartado: sumar la conexión perdida al contador de abandonos (castiga una caída sin decisión); que el servidor distinga un cierre ordenado del canal de una falla (no hay confirmación); abandonar en silencio al cerrar la ventana.
- dónde vive: secciones 3, 4.8 y lote 6 de la propuesta. Sin código todavía.

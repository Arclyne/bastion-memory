---
tipo: tarea
id: T-182j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-182j · Huecos 2: mostrar el fin si la partida termina durante el versus
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/07-partida-sanciones.md`, H2 y N1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, poco probable (cuenta de 3 s, `MatchClockPolicy`)
- qué pasa: la pantalla de fin se crea al acabar la cuenta del versus y no revisa si la partida ya terminó. Si en esos segundos el rival cierra el juego y confirma el abandono, o una sanción lo saca, el que se queda ve «¡Ganaste!» en el tablero sin la pantalla de fin. Su única salida, «Salir de la partida», le dice «Cuenta como derrota y {0} gana la partida…» y «Vas a perder elo.», aunque el servidor guardó su victoria y su elo. En cuatro las salidas sí se recuperan; el fin no.
- qué pide el caso de uso: CU-18 (mostrar el resultado) y CU-17 FA-02.
- propuesta (Claude eligió, sin aprobar): que la pantalla de fin revise al crearse si la partida ya terminó, o que el aviso de fin se guarde hasta que exista.
- código (desde `bastion/src/`): `Bastion.Client/Screens/Navigator.cs:163-171, 470-486`; `Screens/Matches/MatchViewModel.cs:40, 213-215`; `MatchPlayViewModel.cs:86, 539-543`; `Closure/MatchEndViewModel.cs:43-44`; `Abandonment/MatchAbandonmentViewModel.cs:262-264, 309-312`.
- relacionado: [[T-153j-huecos-mostrar-el-resultado-cuando-la|T-153j]], [[T-179j-huecos-2-cerrar-o-refrescar-la|T-179j]].
- avance (2027-01-02, visto en el juego): resuelta en el PR Arclyne/bastion#132, abierto y sin fusionar ([[D-394j-el-final-de-una-partida-siempre|D-394j]]). Borrar esta tarea cuando se fusione.
- hecho cuando: una partida que termina durante el versus muestra su pantalla de fin
- bloqueada por: nada

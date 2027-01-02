---
tipo: tarea
id: T-153j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-153j · Huecos: mostrar el resultado cuando la partida termina sin aviso
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 7); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: si el aviso de fin no llegó y el jugador intenta mover, el cliente termina la partida sin ganador ni pantalla de fin: «Partida terminada». El botón «Salir de la partida» abre «Cuenta como derrota» y «Vas a perder elo.». CU-18 EX-03 pide mostrar el resultado leído del servidor.
- propuesta (Claude eligió, sin aprobar): pedir el estado y mostrar la pantalla de fin; si no se puede, «La partida ya terminó. El resultado está en tu historial.» con «Ir al menú» en lugar de la confirmación de abandono.
- código (desde `bastion/src/`): `Bastion.Client/Screens/Matches/MatchPlayViewModel.cs:444-450, 623-627`; `Bastion.Client/Screens/Matches/MatchViewModel.cs:204-209`; `Bastion.Client/Screens/Matches/Abandonment/MatchAbandonmentViewModel.cs:60, 262-265, 321-325`.
- para invitados (segunda revisión, caso 08, confirmado por Fable): la propuesta manda al historial, pero el invitado no tiene: el servidor se lo niega y ve «Esta opción es solo para cuentas registradas.»; tras cerrar el juego tampoco puede volver a su cuenta. Hace falta un texto aparte para invitados.
- avance (2027-01-02): resuelta. Al mover, desde el PR Arclyne/bastion#131; con tablas y abandono, en el PR Arclyne/bastion#132, abierto y sin fusionar ([[D-394j-el-final-de-una-partida-siempre|D-394j]]), visto en el juego. El juego pide la partida y enseña su resultado, también a un invitado. Borrar esta tarea cuando se fusione.
- hecho cuando: una partida terminada sin aviso muestra su resultado o dice dónde verlo
- bloqueada por: nada

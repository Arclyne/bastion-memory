---
tipo: tarea
id: T-144j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-144j · Huecos: no decir que la jugada falló cuando quizá llegó
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, áreas 6 y 7); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: se pierde la respuesta de una jugada que el servidor sí aplicó, incluso la ganadora, y el jugador lee «No se pudo enviar la jugada. Inténtalo de nuevo.»; el aviso no se borra cuando la jugada llega. Si cierra la ventana, el juego cree que la partida sigue y muestra «¿Abandonar la partida?», «Cuenta como derrota y {rival} gana la partida.» y «Vas a perder elo.», aunque ya ganó; si confirma, el juego se cierra y al volver no ve nada. El resultado real sí está guardado y sale en el historial.
- propuesta (Claude eligió, sin aprobar): «No sabemos si tu jugada llegó. Espera un momento mientras lo comprobamos.» y borrar el aviso al llegar la jugada; sin conexión al cerrar, «No hay conexión. No sabemos cómo va tu partida; si cierras, revisa después tu historial.»
- código (desde `bastion/src/`): `Bastion.Client/Screens/Matches/MatchPlayViewModel.cs:376-393, 633-644, 670-674`; `Bastion.Client/Screens/Matches/MatchViewModel.cs:84`; `Bastion.Client/Screens/Navigator.cs:154-161`; `Bastion.Client/Screens/Matches/Abandonment/MatchAbandonmentViewModel.cs:309-313`.
- corrección (segunda revisión, caso 05, confirmada por Fable): el aviso tampoco se borra al volver a la partida tras reconectar; solo se va al tocar el tablero (`MatchPlayViewModel.cs:139, 232`; `GoOffline` y `ApplyRejoinedMatch` en `:250-283` no lo tocan), y convive con «Volviste a la partida.» y un tablero que ya trae la jugada aplicada.
- para invitados (segunda revisión, caso 08, confirmado por Fable): la propuesta manda al historial, pero el invitado no tiene: el servidor se lo niega y ve «Esta opción es solo para cuentas registradas.»; tras cerrar el juego tampoco puede volver a su cuenta. Hace falta un texto aparte para invitados.
- consecuencias (segunda revisión, caso 09, confirmadas por Fable): al cerrar sin conexión y confirmar, el servidor aplica la ausencia de 60 s sin elo, quien cerró puede ganar por camino más corto (`Match.cs:659-673`) y, si reabre antes de 60 s, vuelve a la partida que «abandonó». D-284j lo aceptó como «Claude eligió (sin aprobar)» y choca con D-278j (la salida decidida sí se castiga); José debe confirmarlo.
- avance (2027-01-01, visto en el juego): en el PR Arclyne/bastion#131, fusionado el 2027-01-02, el aviso ya no sale si la jugada llegó, y se borra cuando el tablero avanza ([[D-389j-el-juego-pregunta-al-servidor-cuando|D-389j]]). Falta la jugada que gana la partida y cerrar el juego sin conexión.
- avance (2027-01-02, visto en el juego): la jugada que gana la partida ya se comprueba si la base no contesta, en el PR Arclyne/bastion#132, fusionado el 2027-01-02 ([[D-396j-si-falla-el-guardado-del-final|D-396j]]). Falta cerrar el juego sin conexión, y el caso en que el final de verdad no se guarda ([[T-141j-huecos-mostrar-bien-el-cierre-pendiente|T-141j]]).
- hecho cuando: una jugada sin respuesta no se presenta como fallo ni como derrota
- bloqueada por: [[Q-27j-huecos-reabrir-los-mensajes-genericos-para|Q-27j]]

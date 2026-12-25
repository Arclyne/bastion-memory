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
- hecho cuando: una jugada sin respuesta no se presenta como fallo ni como derrota
- bloqueada por: [[Q-27j-huecos-reabrir-los-mensajes-genericos-para|Q-27j]]

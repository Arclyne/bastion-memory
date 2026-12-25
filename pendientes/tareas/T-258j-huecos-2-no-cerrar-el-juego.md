---
tipo: tarea
id: T-258j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-258j · Huecos 2: no cerrar el juego si el abandono confirmado falla
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/38-transversal-cerrar-ventana.md`, N1, hallazgo de Fable); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media-baja, poco probable
- qué pasa: al confirmar el cierre del juego en partida, el juego se cierra aunque el abandono falle (red caída o sesión vencida); «No se pudo cerrar la partida. Inténtalo de nuevo.» nunca se ve. El diálogo prometió «Vas a perder elo.», pero el servidor lo trata como desconexión (sin elo ni contador de abandonos), o como derrota por reloj si la sesión venció. No sigue la idea de [[D-285j-salir-a-proposito-se-castiga-y|D-285j]] (salir a propósito se castiga).
- propuesta (Claude eligió, sin aprobar): si el abandono falla, mostrar el error y dejar elegir entre reintentar y cerrar igual, diciendo que la partida seguirá su curso.
- código (desde `bastion/src/Bastion.Client/`): `Screens/Matches/.../MatchAbandonmentViewModel.cs:153-158, 315-343, 366-374`; `Screens/Navigator.cs:448-451`.
- hecho cuando: el jugador sabe si su abandono se registró antes de que el juego se cierre
- bloqueada por: nada

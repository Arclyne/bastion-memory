---
tipo: tarea
id: T-179j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-179j · Huecos 2: cerrar o refrescar la confirmación de abandono cuando cambia la partida
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/03-partida-concurrencia.md` H4 y N1, `05-partida-estado-viejo.md` H2 y N1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media en cuatro, baja en duelo; poco probable
- qué pasa: la confirmación de abandono pide su vista previa una sola vez, al abrirse, y nada la cierra ni la refresca después. Si sale otro jugador, si se cae la conexión y se vuelve, o si la partida termina mientras está abierta, sigue mostrando el puesto, los jugadores que quedan y el elo de antes («Quedas en {0}… La partida sigue para los otros {1} jugadores.», «Perderás {0} de elo: de {1} a {2}.»), o «Vas a perder elo.» si la vista previa falló por la caída. Puede quedar junto al diálogo de fin con «Cuenta como derrota…» sobre una partida cerrada; si confirma, va al menú sin mensaje. Confirmar actúa sobre el estado real del servidor.
- qué pide el caso de uso: CU-17 paso 2 (explicar la consecuencia) y FA-04.
- propuesta (Claude eligió, sin aprobar): volver a pedir la vista previa cuando sale un jugador o al volver a la partida, y cerrar la confirmación cuando la partida termina o el jugador queda fuera.
- código (desde `bastion/src/`): `Bastion.Client/Screens/Matches/Abandonment/MatchAbandonmentViewModel.cs:50, 127-158, 179-211, 255-322`; `AbandonmentText.cs:37-60`; `Screens/Matches/MatchView.cs:74, 91`; `Screens/Matches/MatchPlayViewModel.cs:338-353`.
- relacionado: [[T-155j-huecos-aclarar-los-casos-menores-de|T-155j]] («Vas a perder elo.» en partida privada), [[T-145j-huecos-aclarar-los-casos-menores-de|T-145j]].
- avance (2027-01-02): resuelta en el PR Arclyne/bastion#132, abierto y sin fusionar ([[D-394j-el-final-de-una-partida-siempre|D-394j]]). En el juego se vio que la pregunta se cierra al terminar la partida; que se actualice cuando sale otro en una de cuatro solo tiene prueba automática. Borrar esta tarea cuando se fusione.
- hecho cuando: la confirmación de abandono nunca muestra un estado viejo ni queda abierta sobre una partida terminada
- bloqueada por: nada

---
tipo: decision
id: D-151a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: reglas
---
# D-151a · El aviso de sanción saca de juego al jugador y luego le avisa
- Angel decidió (2026-11-30): construir los avisos en vivo y la salida de partida del sancionado como lo propuso el coordinador: al aplicar un strike el servidor avisa al sancionado en el momento, le muestra el motivo, en silencio de chat bloquea el chat, en suspensión o baneo lo saca de la sala o partida y lo regresa al inicio de sesión, y en partida cuenta como abandono para los demás.
- porqué: en la prueba en vivo con luis_quo (2026-11-30) el sancionado seguía viendo la sala y el chat como si nada hasta su siguiente acción.
- Claude eligió (sin aprobar):
  - Un solo aviso nuevo por el canal de notificaciones: `SanctionAppliedNotification` con `SanctionAppliedScope` (`Chat` o `Account`) y `EndsAt` (vacío si es permanente). El motivo que ve el jugador es «varios jugadores te reportaron» y la fecha de fin; no se manda el número de strike.
  - En sanción de cuenta, `ReportService` primero lo saca de juego y al final avisa: termina su búsqueda (`IMatchmakingQueue.TryRemove`), lo saca de la sala (ya existía) y registra su partida en curso como abandono con `IMatchAbandonmentService.AbandonForSanction`, que corre dentro de `IMatchGate` como una desconexión. Así los rivales ven el abandono y no un «rival desconectado» antes. Cada paso registra su propia falla y el aviso sale igual, porque el reporte y la sanción ya se guardaron. Fable 5.2 recomendó ese orden como asesor.
  - El cliente, al recibir una sanción de cuenta, cierra el canal, abre el inicio de sesión y muestra «Tu cuenta fue suspendida» con la fecha o «Tu cuenta fue bloqueada» (`Navigator`, `LoginViewModel.ShowSanction`). En sanción de chat bloquea el chat global, el privado y el de partida con el texto de silencio que ya existía.
  - Una sesión cerrada no vuelve: si la reconexión en partida o la del menú recibe `InvalidSessionException`, deja de reintentar y regresa al inicio de sesión con «Tu sesión terminó. Vuelve a iniciar sesión.» (cualquier sesión vencida muestra ahora ese aviso). Al entrar, el inicio de sesión dice que la cuenta está suspendida. Sale de la prueba en vivo: el cliente de luis_quo baneado se quedó en «Reconectando...» para siempre.
  - `IPlayerReportService.ReportPlayer` devuelve `Lookup<Sanction>` y se borra `ReportOutcome`. Por E-07, `SanctionFollowUp` (sala, cola y avisador) y `MatchAbandonmentFollowUp` (cierre y compuerta), como los demás registros de seguimiento.
- descartado: que el servidor cierre él mismo el canal del sancionado (las sesiones ya quedan cerradas y cualquier llamada falla); depender de que el cliente se desconecte para sacarlo de la cola; mandar el número de strike.
- dónde vive: PR Arclyne/bastion#57 (rama `sanction-notices`), fusionado en main 787aabb el 2026-11-30. En el juego, el strike 2 en vivo regresó al login a sofia_salto con la fecha (2026-11-30); falta el resto de T-63a. José no lo ha visto.

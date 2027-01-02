---
tipo: tarea
id: T-146j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-146j · Huecos: notar a tiempo la caída de red en partida
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 7); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta
- qué pasa: el servidor solo se entera cuando el canal de avisos se cierra o falla. Si la red cae sin cerrar la conexión, eso pasa al fallar un envío o al vencer la inactividad del canal, hasta 3 minutos; la señal de vida va en un solo sentido. Mientras tanto los 60 s no empiezan, el rival no ve la tarjeta de ausencia y el vigilante revisa los relojes antes que las ausencias: con 5 minutos de reloj el jugador pierde por tiempo con elo, justo el caso que la regla de desconexión quería proteger.
- propuesta (Claude eligió, sin aprobar): notar la falta de señal de vida en unos 60 s, menos que el reloj más corto.
- código (desde `bastion/src/`): `Bastion.Server.Host/Sessions/NotificationChannelRegistry.cs:106-108, 450-468`; `Bastion.Server.Host/ServiceBindings.cs:11, 33-36`; `Bastion.Contracts/Sessions/ISessionService.cs:25-26`; `Bastion.Server.Host/Matches/MatchClockBackgroundService.cs:58-59`; `Bastion.Domain/Matches/Match.cs:369-384`.
- relacionado: D-278j, D-287j (la caída real no se probó).
- avance (2027-01-02, visto en el juego): resuelta en el PR Arclyne/bastion#133, abierto y sin fusionar ([[D-402j-una-senal-cada-15-segundos-y|D-402j]]), y Angel aceptó los tiempos ([[D-411a-senal-cada-15-segundos-y-45|D-411a]]). Borrar esta tarea cuando se fusione.
- hecho cuando: probado en vivo quitando la red a un cliente: la tarjeta de ausencia sale a tiempo
- bloqueada por: la fusión del PR Arclyne/bastion#133.

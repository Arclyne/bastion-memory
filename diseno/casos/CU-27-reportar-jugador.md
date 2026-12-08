---
tipo: caso
id: CU-27
nombre: Reportar a un jugador
prioridad: Must
categoria: Obligatorio
estado: parcial
decisiones: REQ D-26, D-142a, D-143a, D-144a, D-145a, D-146a, D-149a, D-151a, D-152a, D-154a, D-159a
verificado: 2026-11-30 (Claude de Angel: código de la rama `report-player` sobre main, compilado y con 2,165 pruebas en verde; el caso de requisitos se leyó completo; no se abrió el juego ni se corrió el script 15); 2026-11-30 tarde (Claude de Angel: main f7aa741 abierto con 4 clientes; los tres strikes probados en vivo y revisados en la base, T-59a)
---
# CU-27 · Reportar a un jugador
Fuente: `requisitos-bastion/casos/CU-27-reportar-jugador.tex` (no se copia).

## Código
- `Bastion.Domain.Moderation`
- `Bastion.Server.Application.Moderation`
- `Bastion.Contracts.Reports`
- `Bastion.Server.Host.Reports`
- `Bastion.Client.Networking.Reports`
- `Bastion.Client.Screens.Reports`

## Nota
- En main: sanciones de chat, palabras prohibidas, el reporte y los strikes automáticos sin moderadores (PR Arclyne/bastion#53; D-142a a D-146a, D-152a), con el script 15_report_players.sql. Prototipo p21_reportar en el lienzo (página perfil).
- En main por el PR Arclyne/bastion#55: el cuadro de descripción muestra su texto y el rechazo de certificado se registra en el log (D-149a).
- En main por el PR Arclyne/bastion#57: el strike avisa al sancionado en vivo con `SanctionAppliedNotification`; en sanción de cuenta lo saca de cola, sala y partida (`IMatchAbandonmentService.AbandonForSanction`) antes de avisar (D-151a). El strike 2 en vivo se vio en el juego el 2026-11-30.
- En main por el PR Arclyne/bastion#59: al entrar con la suspensión vencida se anota `SUSPENSION_LIFTED` en `ModerationLog`, y `Sanction.IsActive` ya considera `EndedAt` (D-154a, script 17_track_ended_sanctions.sql).
- En main por el PR Arclyne/bastion#60: «Reportar» en cada mensaje ajeno del chat del lobby (D-159a); se vio en el juego el 2026-11-30.
- Falta: probar el resto de los avisos en vivo (T-63a, con el strike 3), el chat del lobby con un apodo largo (T-71a), correr el script 17 y ver `SUSPENSION_LIFTED` (T-67a), lo que quedó sin probar en T-59a y el icono de T-68a.

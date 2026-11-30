---
tipo: caso
id: CU-27
nombre: Reportar a un jugador
prioridad: Must
categoria: Obligatorio
estado: parcial
decisiones: REQ D-26, D-142a, D-143a, D-144a, D-145a, D-146a, D-149a, D-151a, D-152a
verificado: 2026-11-30 (Claude de Angel: código de la rama `report-player` sobre main, compilado y con 2,165 pruebas en verde; el caso de requisitos se leyó completo; no se abrió el juego ni se corrió el script 15); 2026-11-30 tarde (Claude de Angel: main f7aa741 abierto con 4 clientes; los tres strikes probados en vivo y revisados en la base, T-59a)
---
# CU-27 · Reportar a un jugador
Fuente: `requisitos-bastion/casos/CU-27-reportar-jugador.tex` (no se copia).

## Código
- `Bastion.Domain.Moderation`
- `Bastion.Server.Application.Moderation`

## Nota
- En main: sanciones de chat, palabras prohibidas y las tablas Report y Sanction, sin operación para reportar.
- Fusionado en main por el PR Arclyne/bastion#53 (3ca5ddd); el mapa aún no se regeneró desde ese commit, así que esta lista no ha pasado a «Código»: el reporte y los strikes automáticos sin moderadores (D-142a), el esquema del script 15_report_players.sql (D-143a), los límites (D-144a), el endpoint de reportes y el diálogo del cliente con sus entradas (D-146a). Prototipo p21_reportar en el lienzo (página perfil).
- En el PR Arclyne/bastion#57 (sin fusionar): el strike avisa al sancionado en vivo con `SanctionAppliedNotification`; en sanción de cuenta lo saca de cola, sala y partida (`IMatchAbandonmentService.AbandonForSanction`) antes de avisar (D-151a).
- En el PR Arclyne/bastion#55 (sin fusionar): el cuadro de descripción muestra su texto y el rechazo de certificado se registra en el log (D-149a).
- Falta: fusionar y probar los avisos en vivo (T-57a, T-63a), la entrada del chat del lobby (T-58a), lo que quedó sin probar en T-59a y los detalles de T-67a y T-68a.

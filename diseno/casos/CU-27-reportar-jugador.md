---
tipo: caso
id: CU-27
nombre: Reportar a un jugador
prioridad: Must
categoria: Obligatorio
estado: parcial
decisiones: REQ D-26, D-142a, D-143a, D-144a, D-145a, D-146a
verificado: 2026-11-30 (Claude de Angel: código de la rama `report-player` sobre main, compilado y con 2,165 pruebas en verde; el caso de requisitos se leyó completo; no se abrió el juego ni se corrió el script 15)
---
# CU-27 · Reportar a un jugador
Fuente: `requisitos-bastion/casos/CU-27-reportar-jugador.tex` (no se copia).

## Código
- `Bastion.Domain.Moderation`
- `Bastion.Server.Application.Moderation`

## Nota
- En main: sanciones de chat, palabras prohibidas y las tablas Report y Sanction, sin operación para reportar.
- En la rama report-player (sin fusionar; al fusionarla se regenera el mapa y esta lista pasa a «Código»): el reporte y los strikes automáticos sin moderadores (D-142a), el esquema del script 15_report_players.sql (D-143a), los límites (D-144a), el endpoint de reportes y el diálogo del cliente con sus entradas (D-146a). Prototipo p21_reportar en el lienzo (página perfil).
- Falta: sacar de la partida y avisos en vivo (T-57a), entradas del chat del lobby y del perfil (T-58a), probar con SQL Server y el juego (T-59a).

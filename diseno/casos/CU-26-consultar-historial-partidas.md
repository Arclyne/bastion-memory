---
tipo: caso
id: CU-26
nombre: Consultar el historial de partidas
prioridad: Should
categoria: Agregado
estado: parcial
decisiones: D-127a
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a)
---
# CU-26 · Consultar el historial de partidas
Fuente: `requisitos-bastion/casos/CU-26-consultar-historial-partidas.tex` (no se copia).

## Código
- `IMatchHistoryService.ListMatchHistory`
- `PlayedMatchService`
- `PlayedMatchRepository`
- `MatchHistoryTranslator`
- `MatchHistoryClient`
- `MatchHistoryViewModel`
- `MatchHistoryPanel`

Rama «match-history», PR Arclyne/bastion#49 (92c4c5b, abierto). Pasan las 1,850 pruebas; nadie abrió el juego (T-42a). Falta el menú del rival y el estado vacío del invitado (T-40a).

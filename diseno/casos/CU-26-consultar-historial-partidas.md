---
tipo: caso
id: CU-26
nombre: Consultar el historial de partidas
prioridad: Should
categoria: Agregado
estado: parcial
decisiones: D-127a, D-282j
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-12-09 (Claude de José: la desconexión en la rama local `disconnection-outcome`, probada en el juego; requisitos de GitHub del 2026-11-29; main sin ese cambio); 2026-12-09 noche (Claude de José: la desconexión ya en main acf0f97, mapa regenerado desde ese commit)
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

En main por el PR Arclyne/bastion#49 (92c4c5b). Pasan las 1,850 pruebas; nadie abrió el juego (T-42a). Falta el menú del rival y el estado vacío del invitado (T-40a).

## Nota
Desconexión (en main por el PR Arclyne/bastion#89, fusionado el 2026-12-09, T-96j, D-300j): cada fila muestra el final propio del jugador, también en cuatro jugadores, y «Sin elo» cuando la partida no movió su elo ([[D-282j-el-historial-muestra-el-final-propio|D-282j]]). Contradice el paso 2, RN-01 y RN-05; cambios propuestos en `bastion2.0/context/revision-desconexion/cambios-requisitos-sad.md` (D-289j).

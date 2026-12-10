---
tipo: caso
id: CU-25
nombre: Consultar el ranking
prioridad: Must
categoria: Obligatorio
estado: con código
decisiones: D-101j, D-102j, D-103j, D-104j, D-105j, D-106j, D-287j
verificado: 2026-11-28 (José: PR Arclyne/bastion#43 compilado, con sus pruebas y una prueba en vivo con dos clientes; main sigue sin este código); 2026-11-29 (Claude de Angel: nombres en Arclyne/bastion main b3b1275 y mapa regenerado desde ese commit; no se compiló, no se corrieron las pruebas ni se abrió el juego); 2026-12-08 (Claude de José: nombres de tipos en main d5ef255, que compila y pasa las 2,372 pruebas; no se abrió el juego); 2026-12-09 (Claude de José: la desconexión en la rama local `disconnection-outcome`, probada en el juego; requisitos de GitHub del 2026-11-29; main sin ese cambio); 2026-12-09 noche (Claude de José: la desconexión ya en main acf0f97, mapa regenerado desde ese commit)
---
# CU-25 · Consultar el ranking
Fuente: `requisitos-bastion/casos/CU-25-consultar-ranking.tex` (no se copia).

## Código
- `ILeaderboardService.ListLeaderboardPage`
- `ILeaderboardService.SearchLeaderboardPlayers`
- `Bastion.Contracts.Leaderboards`
- `Bastion.Server.Host.Leaderboards`
- `Bastion.Server.Application.Ranking`
- `Bastion.Client.Networking.Ranking`
- `Bastion.Client.Screens.MainMenu.Leaderboard`
- `Bastion.Domain.Statistics`

## Nota
PR Arclyne/bastion#43 (rama `leaderboard`), fusionado en main 034adc9 el 2026-11-28:
- en el servidor, `ILeaderboardService` en el endpoint `leaderboard`, con `RankingService` y `ModeStatisticRepository`;
- en el cliente, la píldora «Ranking» y `LeaderboardPanel` sobre el menú principal (D-101j);
- en la base, nada nuevo: el índice `IX_ModeStatistic_Ranking` ya cubre el orden (D-102j); los datos de demostración salen de `04_insert_leaderboard_demo.sql`.

José lo probó en vivo el 2026-11-28 con dos clientes, incluidas las dos páginas y una partida clasificatoria tras la cual el ranking mostró el elo nuevo. Lo que faltó probar está en T-27j y lo pendiente en T-28j.

Después llegaron:
- el PR Arclyne/bastion#56: el botón de perfil de cada fila abre la tarjeta del jugador (CU-08);
- el PR Arclyne/bastion#84: quita el botón «Buscar partida» de la fila sin clasificar;
- el PR Arclyne/bastion#86: el icono o la foto de cada jugador en el ranking y en el menú principal.

Ninguno de los tres se ha probado en el juego.

Desconexión (en main por el PR Arclyne/bastion#89, fusionado el 2026-12-09, T-96j, D-300j): una partida que alguien terminó por desconexión no suma a su `ModeStatistic`, así que no cuenta para las cinco de RN-01 (D-287j). Falta decirlo en el caso: `bastion2.0/context/revision-desconexion/cambios-requisitos-sad.md` (D-289j).

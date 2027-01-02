---
tipo: caso
id: CU-08
nombre: Consultar el perfil de otro jugador
prioridad: Must
categoria: Obligatorio
estado: parcial
decisiones: D-118a, D-123a, D-126a, D-138a, D-150a, D-155a, D-230a, D-367j, D-368j
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-11-30 (código de la rama player-card, PR #56); 2026-12-31 (Claude de José: rama del PR Arclyne/bastion#128, compilada, con sus pruebas y probada en el juego; main sigue sin esos cambios)
---
# CU-08 · Consultar el perfil de otro jugador
Fuente: `requisitos-bastion/casos/CU-08-consultar-perfil-otro-jugador.tex` (no se copia).

Prototipo: canvas de alta fidelidad, página «04 · Perfil», tarjetas p01 (tu tarjeta, FA-02), p03, p04, p07, p08, p10 (FA-08), p11, p15, p16 y p18 (D-123a).

## Código
- `IProfileService.GetProfile`
- `ProfileQueryService`
- `ProfileClient`
- `PlayerCardViewModel`
- `PlayerCardView`
- OpenLinkDialogViewModel y OpenLinkDialogView (FA-08, en el parche de D-230a, aún no en main ni en el mapa)
- En la rama player-card (PR #56), todavía fuera del mapa porque el mapa se genera desde main: PlayerCardActionsViewModel, SharedMatchRowViewModel, HeadToHeadPolicy, HeadToHeadScore e IPlayedMatchRepository.ListSharedFinished.

La tarjeta propia (FA-02) está en main por el PR Arclyne/bastion#48 (D-126a). La de otro jugador, con marcador (D-138a), últimas partidas juntos y acciones, está en main por el PR Arclyne/bastion#56 (D-150a); desde amigos se probó en el juego y desde la clasificación falta confirmar el arreglo a7dd47e (T-62a). Faltan abrirla desde el historial y el final de partida (T-61a), abrir enlaces (FA-08): hecho en el parche de D-230a (icono y nombre del canal, aviso con la dirección completa y navegador), sin aplicar en main ni probar en el juego (T-84a); el invitado no ve tarjetas (D-155a). «Historial» ya abre el historial de CU-26 (D-127a, PR Arclyne/bastion#49). La tarjeta propia pasa las pruebas y Angel la vio funcionar en el juego (2026-11-29).

Revisión de diciembre, PR Arclyne/bastion#128, fusionado el 2027-01-02: no muestra datos del jugador anterior, va de acuerdo con la lista de amigos, apaga «Retar» si no está conectado (D-367j) y abre desde el historial (D-368j). Falta abrirla desde el final de partida (T-61a).

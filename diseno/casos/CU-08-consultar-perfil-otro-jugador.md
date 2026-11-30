---
tipo: caso
id: CU-08
nombre: Consultar el perfil de otro jugador
prioridad: Must
categoria: Obligatorio
estado: parcial
decisiones: D-118a, D-123a, D-126a, D-138a
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a)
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

Hecha solo la tarjeta propia (FA-02), en main por el PR Arclyne/bastion#48 (D-126a). Falta la tarjeta de otro jugador, con su marcador según D-138a, abrir enlaces (FA-08, T-39a). «Historial» ya abre el historial de CU-26 (D-127a, PR Arclyne/bastion#49). Pasan las pruebas y Angel la vio funcionar en el juego (2026-11-29).

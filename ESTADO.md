---
tipo: estado
verificado: 2026-11-17 (fachadas por nombres de tipos; Arclyne/bastion@6dfb198 leído desde GitHub por estructura; requisitos y SAD por sus listas; no se compiló ni se abrió el juego); 2026-11-28 (José: main 05c564b con el PR #42 fusionado y el PR #43 del ranking, compilados y probados en vivo; después main 034adc9 con el #43 fusionado y el PR #44 del registro, compilado y probado en vivo); 2026-11-29 (Claude de Angel: main b3b1275 con los PR #42, #43 y #44 fusionados; mapa regenerado desde ese commit; estados por nombres de tipos y operaciones, sin compilar ni abrir el juego)
---
# Estado

Bastión está en construcción: servidor y cliente en `Arclyne/bastion` (7 proyectos, 3 de pruebas), con partida clasificatoria de dos jugadores jugable de principio a fin según el journal de José. Entrega por incrementos semanales que el profesor audita.

Esta nota solo cambia cuando cambia lo que existe en el proyecto. Lo que se mueve cada sesión lo arma `python3 herramientas/ver.py inicio`.

## Existe (con código)
- Inicio de sesión con bloqueo por intentos y bitácora de accesos (CU-01), con segundo factor (FA-10) y verificación de una cuenta pendiente (FA-08).
- Registro de cuenta con código de verificación por correo (CU-02): PR Arclyne/bastion#44, fusionado en main b3b1275 el 2026-11-28. Requiere el script 10, `Security:VerificationCodeKey` y la sección `Mail` (ficha de CU-02).
- Segundo factor con Google Authenticator: activar y desactivar desde Ajustes (CU-05, CU-06). PR Arclyne/bastion#42, fusionado en main 05c564b. Requiere el script 09 y `Security:TwoFactorKey`.
- Ajustes, sección Cuenta: cambiar la contraseña (CU-04) y cerrar sesión (CU-01 RN-17), con el segundo factor en su fila. PR Arclyne/bastion#47 sin fusionar; pruebas en verde y probado en vivo por Angel el 2026-11-29 (D-121a).
- Ranking global y de amigos, con búsqueda (CU-25): PR Arclyne/bastion#43, fusionado en main 034adc9.
- Emparejamiento clasificatorio con confirmación de presencia (CU-09).
- Salas privadas con pantalla: crear, unirse con código y expulsar (CU-10, CU-11, CU-12; PR #40).
- Partida: mover peón, colocar muro, abandonar; tablero 3D en el cliente (CU-13, CU-14, CU-17).
- Tablas y reconexión a una partida en curso (CU-15, CU-19; PR #39).
- Chat de partida, de lobby y privado, con filtro de palabras y sanciones de chat (CU-20, Q-07a).
- Amigos: buscar, solicitar, aceptar, rechazar, eliminar (CU-21, CU-22, CU-24).
- Idiomas es-MX y en-US.
- Estándar v2.4 y 65 decisiones de José sobre cómo aplicarlo.

## Fachada (existe pero no hace lo que aparenta)
- `MatchStatus.PendingClose` y `AccountType.Guest` (`Account.CreateGuest`): valores sin flujo que los use (CU-18, CU-03). `PendingClose` se va a quitar (D-117a, T-32a).
- `MatchEndReason.Resignation` y los textos «Te rendiste» sin uso: rendirse se juntó con abandonar (CU-16, D-090a).

## A medias
- Cierre de partida por meta, abandono y reloj de turno (PR #38); los reintentos de un cierre que falla están en main (PR Arclyne/bastion#46, c040561), probados en vivo (CU-18, D-117a).
- Reportes: solo sanciones y tablas (CU-27).
- Registro, segundo factor y ranking: lo que faltó probar y lo pendiente está en T-20j a T-30j. José los probó en vivo sobre sus ramas; nadie ha probado main b3b1275 con los tres juntos.
- Los PR #38, #39 y #40 (2026-11-19) no tienen bitácora: no consta qué se probó.
- Perfil (en main por el PR Arclyne/bastion#48, 955b77c): editar perfil (CU-07, D-125a; probado en el juego por Angel) y la tarjeta propia (CU-08 FA-02, D-126a; pasan las 1,745 pruebas y Angel la probó en el juego). Falta la tarjeta de otro jugador (Q-18a).
- Historial de partidas (CU-26, D-127a) y retar a un amigo (CU-23, D-128a): en main por el PR Arclyne/bastion#49 (92c4c5b); pasan las 1,850 pruebas, falta probarlo en el juego (T-42a).
- Iconos dibujados y foto de perfil (CU-07, D-130a): PR Arclyne/bastion#50 (2ad84a0, abierto); compila, sin pruebas corridas ni juego abierto. Antes de abrir el servidor hay que correr `database/13_add_profile_photo.sql`.

## Falta (sin código)
CU-03. Detalle: `python3 herramientas/ver.py casos`.

## Sin probar o sin saber
- Claude no compiló, no corrió las pruebas ni abrió el juego. Los estados salen de nombres de contratos y carpetas (T-06a).
- Si la revisión del código contra el estándar terminó (Q-08a).
- El mapa del código se regeneró el 2026-11-29 desde la copia de Angel en la rama `profile` (PR #48); falta el archivo `.repo` en cada computadora (T-03a).
- Rúbricas y fechas de los entregables: no están en el vault (Q-01a).
- La sincronización real entre dos computadoras: el vault aún no es un repositorio (T-01a).

## Contradicciones abiertas entre estándar, requisitos, SAD y código
Q-02a, Q-03a, Q-04a, Q-05a, Q-06a, Q-07a.

## Frases gatillo
| La persona dice | Claude hace |
|---|---|
| "cierra sesión" | protocolo de cierre de `CLAUDE.md` |

## Avisos
- El journal completo de la revisión de José está en `archivo/` (copia del 2026-11-11).

---
tipo: estado
verificado: 2026-11-17 (fachadas por nombres de tipos; Arclyne/bastion@6dfb198 leído desde GitHub por estructura; requisitos y SAD por sus listas; no se compiló ni se abrió el juego); 2026-11-28 (José: main 05c564b con el PR #42 fusionado y el PR #43 del ranking, compilados y probados en vivo; después main 034adc9 con el #43 fusionado y el PR #44 del registro, compilado y probado en vivo); 2026-11-29 (Claude de Angel: main b3b1275 con los PR #42, #43 y #44 fusionados; mapa regenerado desde ese commit; estados por nombres de tipos y operaciones, sin compilar ni abrir el juego); 2026-11-30 (Claude de Angel: main cfc35ae con los PR #47 a #51 fusionados; mapa regenerado desde ese commit; compila y pasan las 2,086 pruebas; no se abrió el juego ni se corrieron los scripts 13 y 14); 2026-11-30 tarde (Claude de Angel: main f7aa741 abierto con servidor y 4 clientes en la Mac de Angel; strikes de CU-27 y búsqueda clasificatoria probados en vivo, revisados en la base y el log)
---
# Estado

Bastión está en construcción: servidor y cliente en `Arclyne/bastion` (7 proyectos, 3 de pruebas), con partida clasificatoria de dos jugadores jugable de principio a fin según el journal de José. Entrega por incrementos semanales que el profesor audita.

Esta nota solo cambia cuando cambia lo que existe en el proyecto. Lo que se mueve cada sesión lo arma `python3 herramientas/ver.py inicio`.

## Existe (con código)
- Inicio de sesión con bloqueo por intentos y bitácora de accesos (CU-01), con segundo factor (FA-10) y verificación de una cuenta pendiente (FA-08).
- Registro de cuenta con código de verificación por correo (CU-02): PR Arclyne/bastion#44, fusionado en main b3b1275 el 2026-11-28. Requiere el script 10, `Security:VerificationCodeKey` y la sección `Mail` (ficha de CU-02).
- Segundo factor con Google Authenticator: activar y desactivar desde Ajustes (CU-05, CU-06). PR Arclyne/bastion#42, fusionado en main 05c564b. Requiere el script 09 y `Security:TwoFactorKey`.
- Ajustes, sección Cuenta: cambiar la contraseña (CU-04) y cerrar sesión (CU-01 RN-17), con el segundo factor en su fila. PR Arclyne/bastion#47, fusionado en main 528bd3f; probado en vivo por Angel el 2026-11-29 (D-121a).
- Ranking global y de amigos, con búsqueda (CU-25): PR Arclyne/bastion#43, fusionado en main 034adc9.
- Emparejamiento clasificatorio con confirmación de presencia (CU-09), con elección de modo y reloj, cuatro jugadores y elo en los tres modos (PR Arclyne/bastion#54, fusionado en f7aa741); pruebas en verde; probado en el juego el 2026-11-30 (emparejamiento por modo y reloj, partida de dos y de cuatro con su elo), con fallas de textos en cuatro (T-65a, T-66a) y partes sin probar (T-60a).
- Salas privadas con pantalla: crear, unirse con código y expulsar (CU-10, CU-11, CU-12; PR #40).
- Partida: mover peón, colocar muro, abandonar; tablero 3D en el cliente (CU-13, CU-14, CU-17).
- Tablas y reconexión a una partida en curso (CU-15, CU-19; PR #39).
- Chat de partida, de lobby y privado, con filtro de palabras y sanciones de chat (CU-20, Q-07a).
- Amigos: buscar, solicitar, aceptar, rechazar, eliminar (CU-21, CU-22, CU-24).
- Idiomas es-MX y en-US.
- Estándar v2.4 y 65 decisiones de José sobre cómo aplicarlo.

## Fachada (existe pero no hace lo que aparenta)
- `MatchEndReason.Resignation` y los textos «Te rendiste» sin uso: rendirse se juntó con abandonar (CU-16, D-090a).

## A medias
- Avisos de sanción en vivo (CU-27, D-151a): PR Arclyne/bastion#57 sin fusionar; pasan las 2,222 pruebas, falta probarlo en el juego (T-63a).
- Cierre de partida por meta, abandono y reloj de turno (PR #38); los reintentos de un cierre que falla están en main (PR Arclyne/bastion#46, c040561), probados en vivo (CU-18, D-117a).
- Reportar a un jugador con strikes automáticos (CU-27, D-142a a D-146a, D-152a): PR Arclyne/bastion#53 fusionado en main (3ca5ddd); los tres strikes probados con el juego abierto el 2026-11-30 (T-59a). Falta sacar de la partida y los avisos en vivo (T-57a), las entradas del chat y el perfil (T-58a) y los detalles de T-67a y T-68a; el texto del reporte y el log de certificado están en el PR Arclyne/bastion#55, sin fusionar (D-149a).
- Recorte de la base (D-139a, D-140a): `database/16_remove_out_of_scope.sql` en main por el PR Arclyne/bastion#52 (a29e21b). Angel corrió el 16 en su base sin error; falta compilar y abrir el juego (T-55a). Antes de abrir el servidor hay que correr el 16 (y el 15 cuando llegue).
- Registro, segundo factor y ranking: lo que faltó probar y lo pendiente está en T-20j a T-30j. José los probó en vivo sobre sus ramas; nadie ha probado main b3b1275 con los tres juntos.
- Los PR #38, #39 y #40 (2026-11-19) no tienen bitácora: no consta qué se probó.
- Perfil (en main por el PR Arclyne/bastion#48, 955b77c): editar perfil (CU-07, D-125a; probado en el juego por Angel) y la tarjeta propia (CU-08 FA-02, D-126a; pasan las 1,745 pruebas y Angel la probó en el juego). La tarjeta de otro jugador (marcador D-138a, últimas partidas y acciones, D-150a) está en la rama `player-card` (PR Arclyne/bastion#56), sin fusionar ni probar en el juego (T-62a).
- Historial de partidas (CU-26, D-127a) y retar a un amigo (CU-23, D-128a): en main por el PR Arclyne/bastion#49 (92c4c5b); pasan las 1,850 pruebas, falta probarlo en el juego (T-42a).
- Iconos dibujados y foto de perfil (CU-07, D-130a): en main por el PR Arclyne/bastion#50 (189bf86); pasan las pruebas de main cfc35ae, falta abrir el juego. Antes de abrir el servidor hay que correr `database/13_add_profile_photo.sql`.
- Invitado acotado (CU-03, D-131j a D-137j): en main por el PR Arclyne/bastion#51 (cfc35ae). Solo se une a salas por código. José corrió el script 14 y lo probó en vivo con los papeles cruzados (T-48j); pendientes en T-47j y T-49j a T-54j. Choca con D-126a y D-127a (T-53j). Antes de abrir el servidor hay que correr `database/14_add_guest_numbers.sql`.

## Falta (sin código)
Ningún caso de uso. Detalle: `python3 herramientas/ver.py casos`.

## Sin probar o sin saber
- Claude compiló main cfc35ae y pasan las 2,086 pruebas (Domain 489, Application 706, Client 891; 2026-11-30), pero no abrió el juego. Los estados salen de nombres de contratos y carpetas (T-06a).
- Si la revisión del código contra el estándar terminó (Q-08a).
- El mapa del código se regeneró el 2026-11-30 desde main cfc35ae. La computadora de Angel ya tiene `.repo`, pero su copia sigue en la rama `profile-photo`, así que `ver.py inicio` verá otra huella hasta que pase a main. Falta `.repo` en la de José (T-03a).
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

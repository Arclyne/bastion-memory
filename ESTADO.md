---
tipo: estado
verificado: 2026-11-17 (fachadas por nombres de tipos; Arclyne/bastion@6dfb198 leído desde GitHub por estructura; requisitos y SAD por sus listas; no se compiló ni se abrió el juego); 2026-11-28 (José: main 05c564b con el PR #42 fusionado y el PR #43 del ranking, compilados y probados en vivo; después main 034adc9 con el #43 fusionado y el PR #44 del registro, compilado y probado en vivo); 2026-11-29 (Claude de Angel: main b3b1275 con los PR #42, #43 y #44 fusionados; mapa regenerado desde ese commit; estados por nombres de tipos y operaciones, sin compilar ni abrir el juego); 2026-11-30 (Claude de Angel: main cfc35ae con los PR #47 a #51 fusionados; mapa regenerado desde ese commit; compila y pasan las 2,086 pruebas; no se abrió el juego ni se corrieron los scripts 13 y 14); 2026-11-30 tarde (Claude de Angel: main f7aa741 abierto con servidor y 4 clientes en la Mac de Angel; strikes de CU-27 y búsqueda clasificatoria probados en vivo, revisados en la base y el log); 2026-11-30 noche (Claude de Angel: main b424d0b con los PR #55 a #61 fusionados; mapa regenerado desde ese commit; sin compilar main completo; prueba en el juego de los PR #55 a #61 sobre una rama local equivalente); 2026-12-08 (Claude de Angel: main d5ef255 con los PR #79 a #86 fusionados, por nombres de tipos y el log de git; mapa regenerado desde ese commit; no se compiló ni se abrió el juego); 2026-12-09 (Claude de José: la desconexión en la rama local `disconnection-outcome`, probada en el juego; requisitos de GitHub del 2026-11-29; main sin ese cambio); 2026-12-09 noche (Claude de José: main acf0f97 con los PR #88 a #91 fusionados, el mismo código que se compiló y probó en el juego en la rama del #91; mapa regenerado desde ese commit; el resto de esta nota no se revisó contra acf0f97); 2026-12-10 (Claude de José: main 59e9a42 con los PR #92 a #110, compilado sin avisos; mapa regenerado desde ese commit; solo se revisaron la línea del mapa y la de idiomas; no se corrieron las pruebas ni se abrió el juego); 2026-12-30 y 2026-12-31 (Claude de José: solo las líneas de cuentas, por los PR #121 a #128 abiertos; main sigue en 42f324ec y el resto de la nota no se revisó); 2027-01-02 (Claude de José: main 00d4edce con los PR #120 a #133; mapa regenerado; solo se revisaron las líneas de cuentas, del mapa y del estándar)
---
# Estado

Bastión está en construcción: servidor y cliente en `Arclyne/bastion` (7 proyectos, 3 de pruebas), con partida clasificatoria de dos jugadores jugable de principio a fin según el journal de José. Entrega por incrementos semanales que el profesor audita.

Esta nota solo cambia cuando cambia lo que existe en el proyecto. Lo que se mueve cada sesión lo arma `python3 herramientas/ver.py inicio`.

## Existe (con código)
- Inicio de sesión con bloqueo por intentos y bitácora de accesos (CU-01), con segundo factor (FA-10) y verificación de una cuenta pendiente (FA-08).
- Registro de cuenta con código de verificación por correo (CU-02): PR Arclyne/bastion#44, fusionado en main b3b1275 el 2026-11-28. Requiere el script 10, `Security:VerificationCodeKey` y la sección `Mail` (ficha de CU-02). Desde el PR #83 (main 9ac7f47) el inicio de sesión y el registro van sin tablilla sobre el tablero en vivo y el registro tiene 5 pasos (D-252a).
- Segundo factor con Google Authenticator: activar y desactivar desde Ajustes (CU-05, CU-06). PR Arclyne/bastion#42, fusionado en main 05c564b. Requiere el script 09 y `Security:TwoFactorKey`.
- Ajustes, sección Cuenta: cambiar la contraseña (CU-04) y cerrar sesión (CU-01 RN-17), con el segundo factor en su fila. PR Arclyne/bastion#47, fusionado en main 528bd3f; probado en vivo por Angel el 2026-11-29 (D-121a).
- Ranking global y de amigos, con búsqueda (CU-25): PR Arclyne/bastion#43, fusionado en main 034adc9. Sin «Buscar partida» (D-243a, PR #84). El chip del menú y las filas muestran el icono o la foto (D-245a, PR #86, main d5ef255; sin probar en el juego, T-86a; el resto de T-46a sigue pendiente).
- Emparejamiento clasificatorio con confirmación de presencia (CU-09): modo y reloj, cuatro jugadores y elo en los tres modos (PR #54), con los arreglos de su prueba (PR #58, D-156a) y la ventana de elo que crece con la espera (PR #61, D-158a); FA-02 queda cubierto por la hoja (D-157a). Probado en el juego el 2026-11-30; sin probar: T-60a, «Ganarás» y el elo de quien sale en Cuatro (T-69a) y que la ventana crece (T-70a).
- Salas privadas con pantalla: crear, unirse con código y expulsar (CU-10, CU-11, CU-12; PR #40).
- Partida: mover peón, colocar muro, abandonar; tablero 3D en el cliente (CU-13, CU-14, CU-17).
- Tablas y reconexión a una partida en curso (CU-15, CU-19; PR #39).
- Chat de partida, de lobby y privado, con filtro de palabras y sanciones de chat (CU-20, Q-07a).
- Amigos: buscar, solicitar, aceptar, rechazar, eliminar (CU-21, CU-22, CU-24).
- Idiomas es-MX y en-US; desde el PR #110 el idioma elegido en Ajustes se guarda en la cuenta (`IAccountSettingsService.ChangePreferredLanguage`, CU-07).
- Estándar v2.8, la versión final, que no se modifica ([[estandar-v2.8]], [[D-404j-el-estandar-v2-8-es-la|D-404j]]), y las decisiones del equipo sobre cómo aplicarlo (`ver.py decisiones estandar`).

## Fachada (existe pero no hace lo que aparenta)
- `MatchEndReason.Resignation` y los textos «Te rendiste» sin uso: rendirse se juntó con abandonar (CU-16, D-090a).

## A medias
- Cierre de partida por meta, abandono y reloj de turno (PR #38); los reintentos de un cierre que falla están en main (PR Arclyne/bastion#46, c040561), probados en vivo (CU-18, D-117a). Los PR #38, #39 y #40 (2026-11-19) no tienen bitácora: no consta qué se probó. Quien no vuelve de una desconexión: desde el PR Arclyne/bastion#89, en main desde el 2026-12-09 (T-96j, D-300j), la partida se decide sin elo (D-278j a D-289j), probada en el juego con dos y cuatro jugadores; pide `database/19_add_disconnection_end.sql`, corrido solo en la base de José. En main también: bitácora sin datos del jugador (PR #90, T-97j) y textos del cliente que dicen menos, con «Demasiados intentos» (PR #91, T-98j). Los requisitos todavía cuentan la regla vieja; el SAD v0.12 ya cuenta la nueva, en el PR Arclyne/bastion_game_sad#8 sin unir (D-290j).
- Reportar a un jugador con strikes automáticos (CU-27): en main el reporte y los tres strikes (PR #53, probados en vivo, T-59a), el texto del reporte (PR #55, D-149a), los avisos en vivo que sacan de juego (PR #57, D-151a), la sanción vencida anotada (PR #59, D-154a) y el reporte desde el chat del lobby (PR #60, D-159a). Sin probar: strike 1 y 3 en vivo, strike en partida y reconexión (T-63a), apodo largo (T-71a), el script 17 (T-67a) y el icono (T-68a).
- El anfitrión que sale pasa la sala al del asiento más bajo (CU-10, D-153a, PR #59); visto en el juego el 2026-11-30.
- Recorte de la base (D-139a, D-140a): `database/16_remove_out_of_scope.sql` en main por el PR Arclyne/bastion#52 (a29e21b). Angel corrió el 16 en su base sin error; falta compilar y abrir el juego (T-55a). Antes de abrir el servidor hay que correr el 15, el 16 y el 17 (T-67a).
- Registro, segundo factor y ranking: lo que faltó probar y lo pendiente está en T-21j a T-30j. José los probó en vivo sobre sus ramas; nadie ha probado main b3b1275 con los tres juntos. El código por correo para el segundo factor (CU-01 FA-10, CU-06; D-330j a D-341j, T-100j) está en main por el PR Arclyne/bastion#120. **Revisión de cuentas de diciembre** (José, D-342j a D-370j): inicio de sesión en los PR Arclyne/bastion#121 y #122, crear cuenta en el #123, modo invitado en el #124, contraseña en el #125, segundo factor en el #126, perfil en el #127, tarjeta de jugador en el #128, buscar partida en el #129 (D-371j a D-377j), salas privadas en el #130 (D-378j a D-386j), mover el peón y colocar un muro en el #131 (D-387j a D-393j), el final de la partida en el #132 (D-394j a D-398j) y la reconexión en el #133 (D-399j a D-403j). Los trece están en main desde el 2027-01-02 (00d4edce); Angel los revisó ese día. Probados en el juego por Claude y con todas las pruebas que no piden Docker. Antes de abrir ese servidor hay que correr los scripts 22 a 26 y actualizar también el juego (T-305j).
- Perfil (en main por el PR Arclyne/bastion#48, 955b77c): editar perfil (CU-07, D-125a; probado en el juego por Angel) y la tarjeta propia (CU-08 FA-02, D-126a; pasan las 1,745 pruebas y Angel la probó en el juego). La tarjeta de otro jugador (D-138a, D-150a) está en main por el PR #56; abre desde amigos y falta confirmar desde la clasificación (T-62a). Enlaces con icono, nombre del canal, aviso y navegador, y solo redes de una lista (D-230a): en main por el PR #79 (a5b197b), sin probar en el juego (T-84a).
- Historial de partidas (CU-26, D-127a) y retar a un amigo (CU-23, D-128a): en main por el PR Arclyne/bastion#49 (92c4c5b); pasan las 1,850 pruebas, falta probarlo en el juego (T-42a).
- Iconos dibujados y foto de perfil (CU-07, D-130a): en main por el PR Arclyne/bastion#50 (189bf86); pasan las pruebas de main cfc35ae, falta abrir el juego. Antes de abrir el servidor hay que correr `database/13_add_profile_photo.sql`.
- Invitado acotado (CU-03, D-131j a D-137j): en main por el PR Arclyne/bastion#51 (cfc35ae). Solo se une a salas por código. José corrió el script 14 y lo probó en vivo con los papeles cruzados (T-48j); pendientes en T-47j, T-49j, T-50j y T-52j. Antes de abrir el servidor hay que correr `database/14_add_guest_numbers.sql`.

## Falta (sin código)
Ningún caso de uso. Detalle: `python3 herramientas/ver.py casos`.

## Sin probar o sin saber
- `ToClientException` → `ToServiceCallException` (D-160a): rama local `rename-service-call-exception` sin commit ni compilar (T-72a). Si se renombran los `ToContract…`: Q-21a.
- Claude compiló main cfc35ae y pasan las 2,086 pruebas (Domain 489, Application 706, Client 891; 2026-11-30), pero no abrió el juego. Los estados salen de nombres de contratos y carpetas (T-06a).
- El mapa del código se regeneró el 2027-01-02 desde main 00d4edce (PR #120 a #133). Antes, el 2026-12-24 desde main 42f324ec (copia local igual a GitHub, hasta el PR #119; los #118 y #119 cambian la barra del menú por botones de icono y ponen el tablero 3D detrás del menú, abiertos en las pruebas en vivo del código por correo). Antes, el 2026-12-10 desde 59e9a42 (PR #92 a #110; el #108 reparte las carpetas grandes por subfuncionalidad y mueve 253 tipos de espacio de nombres). Nadie abrió el juego tras los PR #79 a #86 (enlaces, entrada nueva, `PlayerDirectory`, ranking con fotos), ni tras los #80 y #82 (bitácora del 2026-12-04). Ramas sin PR: `split-matches-folder` (D-251a, af06b6f) parte `Server.Application/Matches` por subfuncionalidad; las pruebas por técnica (D-250a) están en `pruebas-criterio.patch` de la carpeta del proyecto.
- Si la revisión del código contra el estándar terminó (Q-08a). La de los 98 commits de los PR #121 a #133, ya en main, dejó 269 faltas sin corregir: [[faltas-al-estandar]]. Rúbricas y fechas de los entregables: no están en el vault (Q-01a).
- La sincronización real entre dos computadoras: el vault aún no es un repositorio (T-01a).

## Contradicciones abiertas entre estándar, requisitos, SAD y código
Q-02a, Q-03a, Q-04a, Q-05a, Q-06a, Q-07a.

## Frases gatillo
| La persona dice | Claude hace |
|---|---|
| "cierra sesión" | protocolo de cierre de `CLAUDE.md` |

## Avisos
- El journal completo de la revisión de José está en `archivo/` (copia del 2026-11-11).

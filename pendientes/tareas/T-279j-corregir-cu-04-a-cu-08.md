---
tipo: tarea
id: T-279j
fecha: 2026-12-31
autor: jose
estado: pendiente
grupo: proyecto
---
# T-279j · Corregir CU-04 a CU-19 donde el juego ya no coincide
- porqué: las revisiones de diciembre dejaron diferencias que no son errores del juego. Siguen a las de la T-276j.
- CU-04: decir cuántas sesiones se cerraron, y el valor nuevo del registro de accesos.
- CU-05 y CU-06: describen un código que manda el servidor; el juego usa una aplicación como Google Authenticator (T-24j).
- CU-07: pone el idioma en la misma ventana (T-43a) y no menciona la foto (T-44a).
- CU-08: dice que un invitado puede ver tarjetas (D-155a dice que no) y que solo las cuentas eliminadas se quedan sin perfil; las suspendidas tampoco se ven.
- CU-09: pide confirmar la partida encontrada (FA-07), mostrar el lugar en la cola y proponer otro modo si tarda (FA-06, D-377j); habla de una pantalla completa de modos (D-157a) y no menciona «¿Sigues ahí?».
- CU-10: dice que la sala se cierra si sale el anfitrión (RN-07; también FA-06 y EX-04), y el equipo decidió que pase a otro (D-153a, D-355j); dice que un invitado puede crearla (T-52j).
- CU-10 y CU-11: piden un chat dentro de la sala, que el equipo dejó fuera, y guardar los miembros en la base; viven en la memoria del servidor.
- CU-13 y CU-14: no dicen qué pasa si no hay ninguna jugada (RN-05 y RN-06 piden hacer siempre algo), y ahora el turno pasa solo (D-392j, D-409a). EX-04 pide conservar el turno si no se sabe si la jugada se guardó; el servidor lo comprueba antes (D-390j). Piden que el estado de la partida llegue con cada rechazo, y el juego lo pide aparte (D-389j). También piden un historial de jugadas con su notación, que el juego no tiene (D-393j).
- CU-15: no dice qué pasa si los dos ofrecen tablas a la vez ni que solo son para partidas de dos. CU-15, CU-17 y CU-18 no dicen que lo vencido se cierra primero ([[D-397j-antes-de-mover-pedir-tablas-o|D-397j]]) ni que el tiempo de una falla no se cobra ([[D-398j-el-tiempo-de-una-falla-del|D-398j]]), [[D-410a-el-reloj-no-se-cobra-durante|D-410a]]. CU-18 pide un número de incidente y «Añadir al rival», que el juego no muestra. CU-16 sigue aparte (T-33a).
- CU-19: pide «Más tarde» al abrir el juego con una partida en curso, y el juego regresa solo; pide ir al menú si la partida llega dañada tres veces, y el juego sigue intentando; no dice que el equipo elegido conserva la partida ([[D-399j-el-juego-vuelve-solo-a-la|D-399j]]) ni los tiempos de la señal ([[D-402j-una-senal-cada-15-segundos-y|D-402j]], [[D-411a-senal-cada-15-segundos-y-45|D-411a]]). Lo demás está en la D-289j.
- hecho cuando: los `.tex` describen lo construido, o el equipo decide cambiar el juego. Lo edita José o Angel.
- bloqueada por: nada.

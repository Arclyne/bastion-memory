---
tipo: pregunta
id: Q-29j
fecha: 2026-12-24
autor: jose
estado: abierta
grupo: proyecto
---
# Q-29j · Huecos: si un reporte sin partida ni sala cuenta para el strike
- qué hay que decidir: tres cuentas de acuerdo pueden banear a cualquiera en 48 h con reportes desde el perfil, sin haber jugado con él. Opción A: solo cuentan para el strike los reportes con partida o sala compartida. Opción B: mantener la regla y dar alguna salida al sancionado. Opción C: aceptar el riesgo y anotarlo.
- qué se sabe: la regla está escrita en CU-27, pero el abuso no aparece como riesgo aceptado. `Bastion.Server.Application/Moderation/PlayerReportService.cs:100-122`; `Bastion.Domain/Moderation/ReportPolicy.cs:14, 48-57`; D-151a.
- recomendación de Claude (sin aprobar), añadida al cerrar la segunda revisión: A, que solo cuenten para el strike los reportes con partida o sala compartida. Reduce el abuso de las tres cuentas (no lo cierra: tres cuentas que compartan una sala con la víctima siguen sumando, `FindSharedRoomId`) y cierra el del mensaje del chat general que suma varios strikes. Cambia CU-27 RN-10, que es de Angel. Que dejen de contar los reportes de quien después fue sancionado es otra regla y se pregunta aparte. Costo: un mensaje ofensivo en el chat general deja de sumar strikes por reporte y queda solo el filtro de palabras; si el equipo quiere sancionar ese chat, el reporte debe ligarse al mensaje y contar una sola vez por mensaje.
- bloquea: [[T-162j-huecos-impedir-que-tres-cuentas-baneen|T-162j]].

Ampliación (segunda revisión, caso 44, confirmado por Fable): el reporte desde el chat general sale sin partida ni sala, igual que desde el perfil, y el mensaje que causó la sanción sigue a la vista con su botón «Reportar»; como los reportes pendientes no caducan, un solo mensaje puede sumar varios strikes. La opción A lo cerraría. También cuentan los reportes de quien después fue sancionado.

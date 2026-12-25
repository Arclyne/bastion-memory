---
tipo: tarea
id: T-162j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-162j · Huecos: impedir que tres cuentas baneen a cualquiera
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 9); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta
- qué pasa: un reporte desde el perfil, sin partida ni sala en común, cuenta igual para el strike; cada cuenta puede repetirlo cada 24 h y una cuenta suspendida sigue recibiendo strikes. Día 0, silencio; día 1, suspensión de 7 días; día 2, baneo permanente. Bastan tres correos; no hay revisión ni apelación y la víctima no sabe quién la reportó.
- código (desde `bastion/src/`): `Bastion.Server.Application/Moderation/PlayerReportService.cs:100-122, 162, 167-173`; `Bastion.Domain/Moderation/ReportPolicy.cs:14, 48-57`.
- relacionado: D-151a, T-63a.
- agravante (segunda revisión, caso 36, confirmado por Fable, baja): una cuenta con la suspensión vencida que no vuelve a entrar sigue acumulando reportes hacia el baneo, porque el conteo solo excluye eliminados y baneados (`PlayerReportService.cs:86, 162`).
- agravante (segunda revisión, caso 44, confirmado por Fable, alta, poco probable): el mensaje del chat general que causó la sanción sigue en la cola de 50 con su botón «Reportar», y los reportes pendientes no caducan (el strike cuenta 3 denunciantes distintos sin ventana de tiempo). Un solo mensaje lleva a silencio, suspensión y baneo con 9 lectores distintos sin esperar, o con los mismos 3 en tres días; el silenciado o suspendido sigue recibiendo strikes (`LobbyChatRoom.cs:44-57`; `ReportPolicy.cs:11, 48-57`; `ReportRepository.cs:45-47, 59-65`; `PlayerReportService.cs:162, 177-184, 210-213`). Además, los reportes de quien después fue sancionado siguen contando, y un sancionado con sesión viva (ventana de T-21j) puede seguir reportando (`SessionVerifier.cs:68-98`).
- hecho cuando: hay una decisión y lo que se cambie queda probado
- bloqueada por: [[Q-29j-huecos-si-un-reporte-sin-partida|Q-29j]]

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
- hecho cuando: hay una decisión y lo que se cambie queda probado
- bloqueada por: [[Q-29j-huecos-si-un-reporte-sin-partida|Q-29j]]

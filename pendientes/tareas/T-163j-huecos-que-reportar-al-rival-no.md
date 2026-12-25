---
tipo: tarea
id: T-163j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-163j · Huecos: que reportar al rival no le dé la victoria al denunciante
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 9); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: si el reporte completa el strike 2, el rival sale como abandono y la partida se califica con elo. El denunciante ve «{rival} abandonó la partida.» justo después de reportar, lo que rompe la regla de no decirle si hubo sanción.
- propuesta (Claude eligió, sin aprobar): decidir el efecto en la partida (por ejemplo, sin elo) y no revelar la sanción.
- hecho cuando: reportar no da ventaja en la partida ni revela la sanción
- bloqueada por: nada

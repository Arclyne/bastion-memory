---
tipo: tarea
id: T-150j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-150j · Huecos: guardar el resultado pendiente para que sobreviva un reinicio
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 7); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: con el cierre pendiente, el resultado vive en memoria. Si el servidor se reinicia antes de guardarlo, todos quedan desconectados y quien no vuelva en 60 s queda decidido por la regla de desconexión, sin elo: quien ganó llegando a la meta pierde el elo y quien abandonó a propósito puede salir sin castigo, o hasta ganar. D-117a acepta perder el resultado, no que cambie el ganador.
- propuesta (Claude eligió, sin aprobar): guardar el resultado pendiente donde sobreviva al reinicio, o no tratar como desconexión a quien ya pidió abandonar.
- código (desde `bastion/src/`): `Bastion.Server.Application/Matches/Closure/MatchCloser.cs:169-200`; `Bastion.Server.Application/Matches/Closure/MatchClosureStore.cs:12`; `Bastion.Domain/Matches/Match.cs:191-235`.
- relacionado: D-117a, D-284j, T-32a.
- hecho cuando: un reinicio con el cierre pendiente no cambia el resultado
- bloqueada por: [[Q-34j-huecos-si-el-abandono-con-el|Q-34j]]

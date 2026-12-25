---
tipo: tarea
id: T-154j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-154j · Huecos: marcar como estimado el elo en partidas de cuatro
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 7); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: quien termina antes que los demás ve, por ejemplo, «1500 » 1520» y «+20». Ese número se calcula al momento y no se guarda; el real se calcula al cerrar toda la partida y ya no cuenta como rival a quien salió después por desconexión (ejemplo: ve +20 y recibe +16). Nadie se lo avisa, y quien abandonó ni siquiera recibe el aviso final. Mientras tanto la partida no sale en el historial y el ranking muestra el elo viejo; en otra partida de cuatro su «de X a Y» no coincide con su elo real.
- propuesta (Claude eligió, sin aprobar): «Elo estimado. Se confirma cuando termine la partida.», o no mostrarlo hasta el cierre.
- código (desde `bastion/src/`): `Bastion.Client/Screens/Matches/Closure/MatchEndViewModel.cs:228-251, 290-303`; `Bastion.Server.Application/Matches/Closure/MatchCloser.cs:217-240, 317-329, 345-351`; `Bastion.Domain/Matches/Match.cs:512-524, 811-832`; `Bastion.Domain/Statistics/EloPolicy.cs:24-46`.
- relacionado: D-156a (su premisa la rompió D-289j).
- hecho cuando: el elo que se muestra antes del cierre no se presenta como definitivo
- bloqueada por: [[Q-35j-huecos-cuando-mostrar-el-elo-en|Q-35j]]

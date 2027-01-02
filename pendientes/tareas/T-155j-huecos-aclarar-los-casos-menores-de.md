---
tipo: tarea
id: T-155j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-155j · Huecos: aclarar los casos menores de fin y conexión
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 7); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- un abandono se muestra como «se desconectó», con elo: es una rama de la regla vieja en `Bastion.Client/Screens/Matches/Closure/MatchEndViewModel.cs:187-192, 203-218`; se activa con una sanción en plena partida o con un abandono hecho con el canal propio caído. Quitar la rama; con abandono, decir abandono.
- «Vas a perder elo.» en una partida privada cuando falla la vista previa: «Si es clasificatoria, perderás elo.» (el texto se eligió en D-296j; lo nuevo es la partida privada).
- tras un reinicio con los dos fuera, el juego culpa al jugador 1 porque el empate lo decide el orden de turno (`Bastion.Domain/Matches/Match.cs:214-215, 643-650`): «Ninguno de los dos volvió a tiempo.»
- un cierre que sí se guardó pero se reportó como fallido se reintenta completo: con jugada final la base la rechaza cada minuto; sin jugada suma otra vez partida y elo (`Bastion.Server.Application/Matches/Closure/MatchCloser.cs:51-58, 242-264, 279-292`). Viene de CU-18 EX-02.
- textos propuestos: Claude eligió, sin aprobar. T-63a prueba los avisos de sanción, no este texto.
- precisión (segunda revisión, caso 07, confirmada por Fable): con una sanción, el rival ve «{0} se desconectó.» solo si el sancionado ya estaba ausente (`Bastion.Client/Screens/Matches/Closure/MatchEndViewModel.cs:189-191`); si estaba conectado ve «{0} abandonó la partida.».
- otro texto (segunda revisión, caso 08): en partida privada, la confirmación de abandono muestra primero «Calculando cuánto elo perderías...» (`MatchAbandonmentViewModel.cs:136`) antes de «Partida privada: no cambia el elo ni las estadísticas de nadie.»; un invitado no tiene elo.
- avance (2027-01-02): el cierre que se guardaba dos veces está resuelto en el PR Arclyne/bastion#132, fusionado el 2027-01-02 ([[D-396j-si-falla-el-guardado-del-final|D-396j]]), y el texto del elo cambió ([[D-395j-el-boton-de-tablas-cuenta-desde|D-395j]]). Faltan los demás casos.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada

---
tipo: tarea
id: T-139j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-139j · Huecos: resolver el peón sin ninguna jugada
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 6); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta
- qué pasa: en partidas de cuatro la regla del camino ignora los peones y no existe «pasar turno». Ejemplo en 9×9: A en e1 sin muros, B en e2, C en e3 y muros verticales en los surcos d1 y e1; A no puede moverse y los muros eran legales. Mientras corre su reloj nadie juega (hasta 10 minutos); A solo puede abandonar con castigo completo o perder por tiempo. Cada clic dice «No puedes mover ahí.» y el peón queda seleccionado sin casillas resaltadas.
- propuesta (Claude eligió, sin aprobar): según la pregunta, y avisar «No tienes jugadas posibles: tu turno pasa.»
- código (desde `bastion/src/`): `Bastion.Domain/Matches/Boards/PathPolicy.cs:51-58`; `Bastion.Domain/Matches/Moves/PawnMovePolicy.cs:25-46`; `Bastion.Domain/Matches/Match.cs:457-483, 850-864`; `Bastion.Client/Screens/Matches/MatchPlayViewModel.cs:152-156, 562-575`.
- avance (2027-01-01, visto en el juego): resuelta en el PR Arclyne/bastion#131, abierto y sin fusionar ([[D-392j-el-turno-de-quien-no-tiene|D-392j]]). Borrar esta tarea cuando se fusione.
- hecho cuando: la posición del ejemplo tiene una salida y una prueba de dominio
- bloqueada por: la fusión del PR Arclyne/bastion#131. Angel ya aceptó la regla ([[D-409a-el-turno-de-quien-no-tiene|D-409a]]).

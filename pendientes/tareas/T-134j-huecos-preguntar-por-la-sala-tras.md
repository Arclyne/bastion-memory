---
tipo: tarea
id: T-134j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-134j · Huecos: preguntar por la sala tras un tiempo agotado
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 5); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: si crear, unirse, retar, aceptar un reto o salir tarda más de 20 s, el servidor ya lo sentó en la sala (o no lo sacó) pero su pantalla no la muestra. Como anfitrión, retar a un amigo le devuelve la sala vieja sin aviso; como miembro no tiene salida. Lee «Algo salió mal. Vuelve a intentarlo.» o «No se pudo responder el reto. Intenta de nuevo.», y al reintentar «Ya estás en una sala.» o «Sal de tu sala privada antes de buscar partida.» sin ninguna sala en pantalla.
- propuesta (Claude eligió, sin aprobar): después del tiempo agotado, preguntar por su sala (la consulta ya existe y solo se usa al abrir el menú) y mostrarla.
- código (desde `bastion/src/`): `Bastion.Client/Screens/MainMenu/Rooms/PrivateRoomViewModel.cs:525-549, 638-679`; `Bastion.Client/Screens/Navigator.cs:306`.
- ampliación (segunda revisión, caso 10, confirmada por Fable): también expulsar, «Listo» y «Cambiar ajustes» dejan la sala vieja si se pierde la respuesta, porque quien origina no recibe su propio aviso; y un reto sin respuesta deja al amigo esperando en una sala que el anfitrión no ve. La causa común va en [[T-187j-huecos-2-resincronizar-la-sala-del|T-187j]].
- avance (2027-01-01): resuelta en el PR Arclyne/bastion#130, abierto y sin fusionar ([[D-381j-tras-una-respuesta-perdida-el-juego|D-381j]]). Se borra cuando se fusione.
- hecho cuando: la pantalla siempre muestra la sala donde el servidor tiene al jugador
- bloqueada por: nada

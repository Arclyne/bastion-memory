---
tipo: pregunta
id: Q-24j
fecha: 2026-12-09
autor: jose
estado: abierta
grupo: estandar
---
# Q-24j · El layout de la bitácora puede escribir el área en lugar del nombre del logger
- **Para José y Angel.** E-87 (11.3.1) dice que el `PatternLayout` agrega fecha, hilo, nivel y nombre del logger. Hoy `%logger` escribe el nombre completo de la clase (`Bastion.Server.Application.Matches.MatchAbandonmentService`) y deja ver capas, carpetas y clases del servidor ([[T-97j-quitar-de-la-bitacora-la-estructura|T-97j]]).
- **Opciones:**
  - (a) `%area`, un convertidor propio que deja solo la carpeta de la funcionalidad (`Rooms`, `Matches`, `Login`); los loggers siguen con `typeof(...)`.
  - (b) `%logger{1}`: solo el nombre de la clase (`RoomService`), sin capas; no necesita el convertidor (una clase menos).
  - (c) dejar `%logger` completo, como dice el texto.
- Claude eligió (sin aprobar): (a). Quien no tiene el código no ve la estructura, y el equipo llega al lugar por la oración y por el `Origin`, que se buscan tal cual en el repositorio.
- José eligió (b) el 2026-12-09: [[D-291j-la-bitacora-escribe-el-nombre-corto|D-291j]]. Queda abierta solo para que Angel la vea; si pide otra opción, se cambia el patrón de los dos `log4net.config`.

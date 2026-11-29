---
tipo: pregunta
id: Q-16a
fecha: 2026-11-23
autor: angel
estado: abierta
grupo: estandar
---
# Q-16a · Una falla interna del servidor viaja como FaultException sin tipo
- **Para el profesor.** Angel lo pregunta en la próxima revisión. Su lectura: no lo ve mal (2026-11-23).
- **Qué pasa hoy:** las fallas internas del servidor (no hay código de sala libre, falla un repositorio o la base) se registran con `_logger.Error(..., ex)` y viajan como `new FaultException(ServerFailureReason)`, sin `<T>` ni `[FaultContract]`. Ejemplo: `RoomService.TranslateRoomFailures`. Hay 17 en `Bastion.Server.Host`. El cliente las convierte en `ServerErrorException` (`ServiceFailureTranslator`, caso `FaultException`).
- **Por qué está así:** E-71 (9.2.1) pide no mandar la causa al cliente porque expone información interna, y su código correcto de frontera de red es este mismo patrón (`throw new FaultException(MatchServerFailureReason)`). E-62 (7.2.2) se cumple: el contrato lo documenta (`IRoomService.JoinRoom`, `<exception cref="FaultException">`).
- **La duda:** si el profesor lo lee como una excepción genérica. [[D-079a-un-rechazo-viaja-como-falla-tipada|D-079a]] pide falla tipada para los **rechazos**; estas no son rechazos y el jugador no puede hacer nada con más detalle.
- **Alternativa si la pide:** una falla tipada sin datos (`ServerFailureFault`) con `[FaultContract]` en cada operación. Se apartaría del ejemplo de E-71.
- No bloquea.

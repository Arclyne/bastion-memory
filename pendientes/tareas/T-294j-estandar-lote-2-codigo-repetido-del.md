---
tipo: tarea
id: T-294j
fecha: 2027-01-02
autor: jose
estado: pendiente
grupo: estandar
---
# T-294j · Estándar, lote 2: código repetido del servidor
- qué corrige: seis bloques que están en dos lugares. Salen `SharedMatchFinder` y `PlayingDeviceMover`, con su interfaz, y `IMatchCloser.PassTurnAndSaveDeparture`, `Account.HasResetPeriodPassed`, `WaitingRoom.TakeOut` y un solo cuerpo en `UnitOfWork.RunInTransaction`.
- cambia: servidor. Son 10 faltas de la lista.
- reglas de la v2.8: 3.5.1, 4.4.1, 5.1.1, 10.1.1 y 10.2.1.
- cuidado: toca las transacciones, así que antes del commit se corren las pruebas con una base temporal, con el permiso de José. También hay que encender el servidor una vez, porque registra dos servicios nuevos.
- ver en el juego: una búsqueda clasificatoria, una sala privada, un reto y salir de una partida de cuatro.
- código: ya está escrito y probado en una copia. En la computadora de José, `bastion2.0/context/revision-estandar/04-lote-2-codigo.md` lo explica y `parches/lote-02.patch` lo aplica.
- hecho cuando: el lote tiene su commit, pasan las pruebas, se vio en el juego y de [[faltas-al-estandar]] se borraron sus renglones y su fila del plan (lote 2).
- bloqueada por: [[T-293j-estandar-lote-1-fallas-sin-declarar|T-293j]].

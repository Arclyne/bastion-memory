---
tipo: pregunta
id: Q-21a
fecha: 2026-11-30
autor: angel
estado: abierta
grupo: estandar
---
# Q-21a · Renombrar los métodos ToContract que nombran el lado del contrato
D-160a renombró `ToClientException` a `ToServiceCallException` con la regla de Angel: los nombres salen del dominio, no de la dirección. Con esa regla, los métodos `ToContract…` del servidor (`MatchTranslator`, `MatchSnapshotTranslator`, `RegistrationTranslator`) y `MatchContractTranslator.ToContractOrientation` del cliente también nombran el lado del contrato y no lo que arman.
Falta decidir: ¿se renombran (y con qué nombres), o se quedan porque en un traductor de contratos «contrato» sí dice qué arma? Lo decide Angel; José no lo ha visto.

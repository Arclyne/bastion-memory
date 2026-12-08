---
tipo: decision
id: D-160a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: estandar
---
# D-160a · El método que traduce la falla de una llamada al servicio se llama ToServiceCallException
- Angel decidió (2026-11-30): `ToClientException` está mal nombrado y se renombra; los nombres salen del dominio, nunca de la dirección (nada de `ToClient`, `ToServer`, `FromX`).
- porqué: «cliente» dice hacia dónde va la traducción, no qué arma. D-062j ya pide que cada método del traductor diga qué arma, como `ToRejectedException` o `ToIllegalWallException`.
- Angel eligió (2026-11-30, entre dos opciones; lo propuso Fable 5.2): `ToServiceCallException`, la excepción con la que termina una llamada fallida al servicio. Mismo nombre en `ServiceFailureTranslator`, `AccountContractTranslator`, `ProfileContractTranslator`, los métodos privados de cada `XxxClient` y los nombres de las pruebas (`TestServiceFailureTranslator`, `TestAccountContractTranslator`).
- descartado: `ToServiceFailureException` (repite la clase y sugiere un tipo que no existe); `ToConnectionException` o `ToServerException` (no cubren `InvalidSessionException` ni los faults propios de cuentas y perfil); `ToCallFailureException` (razonable, quedó de segunda opción).
- fuera de esta decisión: los métodos `ToContract…` del servidor (`MatchTranslator`, `MatchSnapshotTranslator`, `RegistrationTranslator`) y `MatchContractTranslator.ToContractOrientation` del cliente también nombran el lado del contrato y no lo que arman; Angel no ha dicho si se renombran (Q-21a).
- dónde vive: rama `rename-service-call-exception` de Arclyne/bastion, sin commit; 21 archivos, solo el renombre. Sin compilar ni correr pruebas (T-72a).

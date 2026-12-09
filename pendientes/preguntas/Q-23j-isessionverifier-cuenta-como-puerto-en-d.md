---
tipo: pregunta
id: Q-23j
fecha: 2026-12-08
autor: jose
estado: abierta
grupo: estandar
---
# Q-23j · ISessionVerifier cuenta como puerto en D-254a
[[D-254a-cada-capa-se-prueba-aislada-con|D-254a]] dice que Application «sale a `Fake…` de los puertos de salida». `ISessionVerifier` no es de salida: lo implementa `SessionVerifier` en Application, y el Host también lo usa como puerto de entrada (`SessionService.Subscribe`). Hoy 20 clases de prueba lo reemplazan con `FakeSessionVerifier`.
José decidió usar el real (D-256j), pero quiere confirmarlo con Angel antes de cambiar las 20 clases.
Falta: que Angel diga si, al escribir D-254a, contaba `ISessionVerifier` como un puerto que se puede reemplazar con un fake.

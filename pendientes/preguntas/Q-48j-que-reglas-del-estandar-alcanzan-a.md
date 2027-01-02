---
tipo: pregunta
id: Q-48j
fecha: 2027-01-02
autor: jose
estado: abierta
grupo: estandar
---
# Q-48j · Qué reglas del estándar alcanzan a las pruebas
El estándar no exime a las pruebas y los acuerdos del equipo no lo aclaran. De esto dependen muchas de las 125 faltas que están solo en las pruebas ([[faltas-al-estandar]], preguntas 1 y 2).
- clases de prueba por tema: la 12.1.1 pide el nombre de la clase examinada. Hay 24 con el nombre de un tema, como `TestPrivateRoomKicks` o `TestMatchRefresh`. Juntarlas dejaría muy largas a `TestPrivateRoomViewModel`, `TestPrivateRoomService` y `TestMatchPlayViewModel`. Un acuerdo que permita `Test` + clase + tema las resuelve, aunque varias tendrían que cambiar de nombre.
- otras reglas: `default!` y `null!`, números y textos sueltos, `ThrowIfNull` en los dobles, preparación repetida, comparar una tupla para revisar dos cosas y pruebas sin bloque de acción.
- falta: que José y Angel digan qué reglas valen igual en `tests/` y cuáles no.
- relacionadas: Q-10j y Q-11j.

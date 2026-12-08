---
tipo: pregunta
id: Q-22a
fecha: 2026-12-03
autor: angel
estado: abierta
grupo: estandar
---
# Q-22a · Un return puede llevar un operador condicional con valores simples
La R-04 de José (D-018j) dice que un `return` lleva una variable, un literal o una sola llamada con argumentos simples. Él mismo admitió tres excepciones: una condición corta (D-019j), un solo operador LINQ (D-035j) y `?? throw` (D-042j). Ninguna habla de `return condición ? a : b;`.
El código lo usa en 17 lugares con valores simples, por ejemplo `return strikeNumber == FirstStrike ? SanctionScope.Chat : SanctionScope.Account;` en `StrikePolicy`. La 4.5.1 (E-48) permite `?:` para elegir entre dos valores simples sin efectos, pero no dice si puede ir dentro de un `return`.
D-184a usó la lectura estricta para no juntar la guarda con el `return`. La guarda se sostiene sola por la 4.2.1, pero falta saber si las 17 se quedan o pasan a una variable.
Falta: que José diga si `return c ? a : b;` con valores simples es una excepción de la R-04, como la condición corta.

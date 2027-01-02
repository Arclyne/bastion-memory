---
tipo: pregunta
id: Q-49j
fecha: 2027-01-02
autor: jose
estado: abierta
grupo: estandar
---
# Q-49j · Cómo se leen las reglas del estándar que dejaron dudas en el código
La revisión de 98 commits contra la v2.8 dejó lecturas abiertas. No se contaron como faltas. El detalle y los ejemplos están en [[faltas-al-estandar]], preguntas 3 a 18.
- 4.2.1: si hace falta la guarda cuando solo el último paso del método está dentro de un `if`. Hay más de 20 así.
- `return`: cuántas partes tiene «una condición corta», si puede llevar llamadas y si la regla vale fuera del `return`. Va junto con la Q-22a.
- `?:` en una propiedad con `=>` de un view model.
- 11.1.1 contra 9.2.1: si un `catch` de Application puede registrar y después lanzar.
- complejidad de 10: si cuentan los `catch` y los brazos de un `switch`.
- 10.1.1: si una clase estática puede recibir el repositorio o la unidad de trabajo como parámetro.
- eventos: si el método que eleva uno se llama siempre `On…` y si `Handle…Requested` vale para el clic y Enter.
- nombres y forma: participios solos, palabras que son sustantivo y verbo, ayudantes en plural, `Try…` que no devuelve `bool`, y el `0` y el `1` sueltos (Q-14a).
- lo que ya venía de antes, como el orden de los métodos privados: si se arregla aparte o se deja.
- de los últimos 13 commits: si una propiedad con `=>` vale cuando la declara una interfaz propia, cómo se registra un rechazo esperado del servidor (11.1.1), si `volatile` vale para un solo `bool` (9.7.3) y si `TryAdd` y `TryRemove` pueden ir directo en el `if` (9.4.4).
- falta: que José y Angel elijan una lectura para cada una y quede como decisión.

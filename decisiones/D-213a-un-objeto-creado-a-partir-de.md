---
tipo: decision
id: D-213a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
---
# D-213a · Un objeto creado a partir de constantes se crea en el constructor
- sobre: E-17, D-211a; resuelve la pregunta abierta sobre «lógica de construcción» que dejó D-211a
- Angel decidió (2026-12-04): crear un objeto con `new` o con una fábrica estática a partir de constantes cuenta como «lógica de construcción» de E-17 y se queda en el constructor. Ejemplos: los 14 `ServiceChannel` de `ServerConnection`, `BastionGame._serverConnection`, los `AvatarView` y `RoomCodeBoxes` de las vistas y las figuras de `ShapeFactory` en `NoticeBox` y `FieldSkin`. A la declaración solo van los valores fijos de D-211a (colecciones vacías, constantes, valores de enum, `string.Empty` y objetos sin argumentos como `Lock` o `ChatCooldown`).
- porqué: crear canales de red y controles es parte de armar el objeto, y así el constructor sigue mostrando de qué está hecho.
- descartado: moverlos a la declaración porque no dependen de los parámetros.
- dónde vive: sin cambio de código.

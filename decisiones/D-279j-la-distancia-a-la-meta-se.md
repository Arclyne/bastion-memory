---
tipo: decision
id: D-279j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: reglas
---
# D-279j · La distancia a la meta se mide en PathPolicy
- sobre: [[T-96j-decidir-la-partida-cuando-un-jugador|T-96j]], [[D-278j-solo-la-conexion-perdida-se-libra|D-278j]], [[D-275j-cada-lote-de-pruebas-decide-que|D-275j]]; lote 1 de la propuesta en `bastion2.0/context/revision-desconexion/propuesta-desconexion.md`.
- José decidió (2026-12-09, «Sí, lote 1»): aprueba la propuesta corregida de desconexión y el lote 1. La pregunta 12 (en cuatro jugadores sin jugadas sale solo el ausente) sigue sin confirmar.
- porqué: la regla de la conexión perdida necesita la distancia de cada peón a su meta, y `WallPolicy` ya tenía esa búsqueda escondida en un método privado que solo decía sí o no.
- Claude eligió (sin aprobar):
  - `PathPolicy` en el dominio con `MeasureShortestPath` (pasos ortogonales, rodea muros, ignora peones) y `HasPathToGoal`; sin camino devuelve la bandera `PathPolicy.NoPath`, nunca `null`.
  - `WallPolicy` pregunta a `PathPolicy` y pierde su búsqueda propia (4.4.1); no cambia ningún comportamiento.
  - `HasPathToGoal` conserva su guarda de nulo (9.4.1) aunque `MeasureShortestPath` ya lanza lo mismo; por eso quitarla es un cambio equivalente.
- pruebas: `TestPathPolicy` con 17 casos (los cuatro turnos en tablero de 7 y de 9, a 0 y 1 paso de la meta, rodeo por un muro, un peón en medio, encierro, turno sin peón y nulos). Pasan las 573 del dominio. De 12 cambios a propósito en una copia, 11 hacen fallar pruebas y el que sobrevive es el equivalente. En el juego (sala privada, dos clientes): el servidor aceptó dos muros que dejan un hueco, el cliente no deja confirmar el que encierra a un peón («Ese muro encerraría a…») y la partida terminó por meta.
- descartado: A\* con distancia Manhattan, mapa de distancias desde la meta y contar peones con saltos (sección 4.1 de la propuesta).
- dónde vive: rama local `disconnection-outcome` en el worktree `bastion2.0/wt-desconexion`, un commit, sin push.

---
tipo: decision
id: D-343j
fecha: 2026-12-29
autor: jose
estado: vigente
tema: seguridad
---
# D-343j · El inicio de sesión no lleva límite por dirección de red
- Jose decidió (2026-12-29, «Sí, sin límite»): no contar los fallos por dirección de red. Queda el bloqueo de cada cuenta.
- porqué: se escribió y se midió en una copia. Frena a quien prueba una contraseña en muchas cuentas, pero cualquiera podría dejar sin entrar a todos los que comparten su dirección, por ejemplo una escuela. El caso de uso no lo pide.
- descartado: contar los fallos en la memoria del servidor y `PartitionedRateLimiter` de .NET.
- conviene volver a verlo si el juego se publica en internet. Descarta la opción B de [[Q-28j-huecos-que-hacer-con-el-bloqueo|Q-28j]].
- dónde vive: sin código. Detalle en `bastion2.0/context/revision-inicio-de-sesion/15-lote-11-limite-por-direccion.md`.

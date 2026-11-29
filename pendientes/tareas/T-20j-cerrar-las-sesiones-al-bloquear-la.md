---
tipo: tarea
id: T-20j
fecha: 2026-11-27
autor: jose
estado: pendiente
grupo: construir
---
# T-20j · Cerrar las sesiones al bloquear la cuenta
- hecho cuando: al bloquearse una cuenta, como pide CU-06 FA-04, el servidor cierra sus sesiones abiertas, el cliente vuelve al inicio de sesión y hay una prueba que lo cubre.
- bloqueada por: no existe en el repositorio ningún método que cierre las sesiones de una cuenta. Hoy, si el jugador se bloquea en Ajustes, su sesión sigue abierta (PR Arclyne/bastion#42).

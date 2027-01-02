---
tipo: tarea
id: T-223j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-223j · Huecos 2: casos menores de bloqueos en cuenta
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/24-cuenta-sanciones.md`, H5); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- al desactivar el segundo factor, un código vencido no deja fila en la bitácora de accesos, aunque CU-06 FA-06 paso 2 la pide también al expirar (`Bastion.Server.Application/Accounts/TwoFactor/TwoFactorVerifier.cs:116-133`).
- la suspensión vencida se anota en la bitácora de moderación por decisión vigente (D-154a, T-67a); CU-01 FA-17 quedó desactualizado y conviene corregirlo.
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#121, fusionado el 2027-01-02: el código vencido queda anotado. Falta: CU-01 FA-17 en los requisitos.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada

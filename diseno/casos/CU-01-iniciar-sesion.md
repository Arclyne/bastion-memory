---
tipo: caso
id: CU-01
nombre: Iniciar sesión
prioridad: Must
categoria: Obligatorio
estado: con código
decisiones: REQ D-01, REQ D-25, D-098j, D-099j
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a)
---
# CU-01 · Iniciar sesión
Fuente: `requisitos-bastion/casos/CU-01-iniciar-sesion.tex` (no se copia).

## Código
- `IAccountService.LogIn`
- `Bastion.Contracts.Accounts`
- `Bastion.Server.Host.Accounts`
- `Bastion.Server.Application.Accounts`
- `Bastion.Domain.Accounts`
- `Bastion.Client.Networking.Accounts`
- `Bastion.Client.Screens.Login`
- `Bastion.Domain.Auditing`
- `Bastion.Server.Application.Auditing`

## Nota
En main el flujo no pide segundo factor.

El PR Arclyne/bastion#42 (sin fusionar) agrega el FA-10:
- `LogIn` responde `TwoFactorRequiredFault` y no abre la sesión;
- `CompleteLogIn` y `AbandonLogIn` cierran el segundo paso;
- el cliente muestra una pantalla propia para el código (D-098j);
- el contador de fallos sigue D-099j.

Pendientes: T-21j.

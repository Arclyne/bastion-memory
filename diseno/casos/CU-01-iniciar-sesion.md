---
tipo: caso
id: CU-01
nombre: Iniciar sesión
prioridad: Must
categoria: Obligatorio
estado: con código
decisiones: REQ D-01, REQ D-25, D-098j, D-099j, D-110j
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-11-28 (José: FA-08 en el PR Arclyne/bastion#44, probado en vivo)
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

El PR Arclyne/bastion#42 (fusionado en main 05c564b el 2026-11-28; el mapa aún no lo refleja) agrega el FA-10:
- `LogIn` responde `TwoFactorRequiredFault` y no abre la sesión;
- `CompleteLogIn` y `AbandonLogIn` cierran el segundo paso;
- el cliente muestra una pantalla propia para el código (D-098j);
- el contador de fallos sigue D-099j.

En main, una cuenta pendiente solo ve un aviso. El PR Arclyne/bastion#44 (registro, sin fusionar) agrega el FA-08: abre la pantalla de verificación del correo con el identificador escrito (D-110j).

Pendientes: T-21j; del FA-08, T-30j.

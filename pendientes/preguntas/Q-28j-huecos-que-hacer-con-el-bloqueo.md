---
tipo: pregunta
id: Q-28j
fecha: 2026-12-24
autor: jose
estado: abierta
grupo: proyecto
---
# Q-28j · Huecos: qué hacer con el bloqueo de una cuenta por otra persona
- qué hay que decidir: cualquiera que vea un apodo deja esa cuenta bloqueada sin fin con una contraseña falsa por hora. Opción A: aceptar el riesgo y solo mejorar el aviso. Opción B: limitar los intentos por equipo o por red además de por cuenta. Opción C: dar una salida por correo aunque la cuenta esté bloqueada.
- qué se sabe: `Bastion.Domain/Accounts/LockoutPolicy.cs:7-27`; el inicio de sesión no tiene límite por red; el código por correo (T-100j) no se envía con la cuenta bloqueada.
- bloquea: [[T-115j-huecos-frenar-el-bloqueo-de-una|T-115j]].
- avance (José, 2026-12-29): descartada la opción B; no hay límite por dirección ([[D-343j-el-inicio-de-sesion-no-lleva|D-343j]]) ni texto que explique el bloqueo ([[D-352j-los-avisos-de-cuenta-no-dan|D-352j]]). Queda decidir la C.

---
tipo: caso
id: CU-05
nombre: Activar el segundo factor
prioridad: Must
categoria: Obligatorio
estado: sin código
decisiones: REQ D-28, D-098j, D-099j
verificado: 2026-11-27 (José: PR Arclyne/bastion#42 compilado, con sus pruebas y una prueba en vivo; main sigue sin este código)
---
# CU-05 · Activar el segundo factor
Fuente: `requisitos-bastion/casos/CU-05-activar-segundo-factor.tex` (no se copia).

## Código
- ninguno

## Nota
En main existen `Account.IsTwoFactorEnabled` y la tabla VerificationCode, pero ninguna operación.

El PR Arclyne/bastion#42 (rama `feature/two-factor`, sin fusionar) construye el caso con Google Authenticator (D-098j):
- en el servidor, `ITwoFactorService` en el endpoint `twofactor`;
- en el cliente, el diálogo de Ajustes con el QR;
- en la base, el script `09_add_two_factor_key.sql`.

Se probó en vivo con un teléfono el 2026-11-27. Al fusionarse: estado «con código», citar sus tipos y regenerar el mapa.

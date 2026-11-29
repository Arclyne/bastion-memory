---
tipo: caso
id: CU-06
nombre: Desactivar el segundo factor
prioridad: Must
categoria: Obligatorio
estado: sin código
decisiones: REQ D-28, D-098j, D-100j
verificado: 2026-11-27 (José: PR Arclyne/bastion#42 compilado, con sus pruebas y una prueba en vivo; main sigue sin este código)
---
# CU-06 · Desactivar el segundo factor
Fuente: `requisitos-bastion/casos/CU-06-desactivar-segundo-factor.tex` (no se copia).

## Código
- ninguno

## Nota
El PR Arclyne/bastion#42 (sin fusionar) construye el caso en dos pasos, contraseña y luego código (D-098j), en el mismo diálogo de Ajustes que CU-05. Se probó en vivo el 2026-11-27.

Falta cerrar las sesiones al bloquear la cuenta (FA-04): T-20j.

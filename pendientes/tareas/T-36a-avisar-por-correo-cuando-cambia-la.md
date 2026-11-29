---
tipo: tarea
id: T-36a
fecha: 2026-11-29
autor: angel
estado: pendiente
grupo: construir
---
# T-36a · Avisar por correo cuando cambia la contraseña
- porqué: CU-04 RN-05 pide avisar por correo del cambio de contraseña y el código de D-121a no lo hace.
- hecho cuando: `PasswordChangeService` manda el aviso al correo de la cuenta después de guardar la contraseña nueva, con su prueba.
- bloqueada por: nada; conviene hacerlo junto con el aviso del segundo factor (T-26j), con el mismo remitente de correo.

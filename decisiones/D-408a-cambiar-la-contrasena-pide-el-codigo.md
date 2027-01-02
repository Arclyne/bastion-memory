---
tipo: decision
id: D-408a
fecha: 2027-01-02
autor: angel
estado: vigente
tema: reglas
---
# D-408a · Cambiar la contraseña pide el código de dos pasos
- sobre: [[T-120j-huecos-pedir-el-segundo-factor-al|T-120j]], [[D-359j-los-avisos-de-seguridad-salen-antes|D-359j]].
- Angel decidió (2027-01-02): si la cuenta tiene activa la verificación en dos pasos, cambiar la contraseña pide también un código: el de la aplicación o el que llega por correo.
- porqué: quien tiene la sesión abierta y sabe la contraseña puede cambiarla, y el dueño no podría recuperar la cuenta porque el juego no tiene recuperación de contraseña. El correo avisa, pero no lo impide.
- porqué los dos códigos: si otra persona activa la verificación, el código de la aplicación queda en su teléfono, y el correo de aviso le dice al dueño que entre con un código por correo y cambie la contraseña (PR Arclyne/bastion#126).
- descartado: dejarlo solo con el aviso por correo; aceptar solo el código de la aplicación.
- cambia CU-04, que hoy solo pide la contraseña actual.
- dónde vive: sin construir. Va en un PR aparte, después de Arclyne/bastion#125, y no lo detiene. Angel no ha dicho quién lo construye.

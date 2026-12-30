---
tipo: tarea
id: T-115j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-115j · Huecos: frenar el bloqueo de una cuenta por otra persona
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, problema común 6); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta
- qué pasa: el apodo se ve en el ranking. Tres contraseñas falsas bloquean 5 minutos, seis 30 y nueve 60, y desde ahí basta una por hora; el contador vuelve a cero tras 24 h sin fallos o con un acceso correcto. El dueño no puede entrar ni con la app; si ya está dentro, no puede cambiar la contraseña ni tocar el segundo factor.
- propuesta (Claude eligió, sin aprobar): según la pregunta; el aviso de bloqueo podría decir «Hubo varios intentos fallidos en tu cuenta. Si no fuiste tú, cambia tu contraseña cuando entres.»
- código (desde `bastion/src/`): `Bastion.Domain/Accounts/LockoutPolicy.cs:7-27`; `Bastion.Server.Application/Accounts/Login/LoginService.cs:71-80`; `Bastion.Server.Host/Accounts/AccountService.cs:42-56`.
- relacionado: T-100j (el código por correo no se envía con la cuenta bloqueada).
- avance (José, 2026-12-29): descartados el límite por dirección ([[D-343j-el-inicio-de-sesion-no-lleva|D-343j]]) y explicar el bloqueo en el aviso ([[D-352j-los-avisos-de-cuenta-no-dan|D-352j]]). Queda aceptar el riesgo o la salida por correo.
- hecho cuando: hay una decisión y lo que se cambie queda probado
- bloqueada por: [[Q-28j-huecos-que-hacer-con-el-bloqueo|Q-28j]]

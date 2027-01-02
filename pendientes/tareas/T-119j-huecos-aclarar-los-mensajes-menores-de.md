---
tipo: tarea
id: T-119j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-119j · Huecos: aclarar los mensajes menores de cuenta y sesión
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- «Escribe el código de 6 dígitos que enviamos a {correo}.» al entrar con una cuenta pendiente, sin haber enviado nada: «Tu cuenta espera el código que enviamos a {correo} al registrarte. Si no lo encuentras o ya pasó un día, pide otro con “Reenviar código”.» (en parte T-30j).
- «No hay conexión / Revisa tu conexión a internet…» cuando el que no responde es el juego: «No pudimos conectar con el juego. Revisa tu internet; si funciona, vuelve a intentarlo en un rato.»
- «Tu sesión terminó» no dice que se cambió la contraseña desde otro equipo; el servidor guarda el motivo y no lo devuelve: «Se cambió la contraseña de tu cuenta desde otro equipo. Inicia sesión con la nueva.»
- «Se acabó el tiempo. Empieza de nuevo.» cuando el paso se invalidó por otra causa: «Este intento ya no es válido. Vuelve a escribir tu contraseña para empezar de nuevo.» (en parte T-26j y T-109j).
- falla justo después de crear la cuenta y luego «nombre ocupado» por su propia cuenta (raro).
- al invitado se le promete volver a iniciar sesión (sanción con fecha, sesión terminada) y un invitado no puede.
- textos propuestos: Claude eligió, sin aprobar. El segundo paso que no revisa la sanción ya está en T-21j.
- cambia con el PR #120 (segunda revisión, caso 30, rama del PR #120, confirmado por Fable): «Se acabó el tiempo» sale también al pedir y al verificar el código del correo (`TwoFactorVerifier.cs:190-204`; `TwoFactorSettingsService.cs:229-242`).
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#122, fusionado el 2027-01-02: texto de la cuenta pendiente, «Se acabó el tiempo» solo cuando es cierto y textos propios del invitado (#124). Falta: «No hay conexión» sigue culpando al internet del jugador y «Tu sesión terminó» no dice que se cambió la contraseña.
- hecho cuando: cada mensaje dice lo que pasó y qué puede hacer el jugador
- bloqueada por: nada

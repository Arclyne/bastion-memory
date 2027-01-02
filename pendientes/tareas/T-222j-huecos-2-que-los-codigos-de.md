---
tipo: tarea
id: T-222j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-222j · Huecos 2: que los códigos de prueba al activar no bloqueen la cuenta
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/24-cuenta-sanciones.md`, H1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, poco probable
- qué pasa: al activar el segundo factor en Ajustes, agotar los 3 códigos de prueba suma un fallo de inicio de sesión para el bloqueo y escribe `TwoFactorFailed`, igual que al entrar. Rondas 1 y 2: «Se acabaron los intentos. Empieza de nuevo.»; a la tercera: «Demasiados intentos. Inténtalo de nuevo en {0} minutos.». Fallar es fácil si la app tiene entradas viejas con la misma etiqueta, y cada «Empieza de nuevo» crea otra llave con esa etiqueta. Completar la activación no reinicia el contador.
- qué piden: CU-05 FA-06 solo pide invalidar el código; D-099j trata el inicio de sesión.
- propuesta (Claude eligió, sin aprobar): que los fallos al activar solo invaliden el paso, sin sumar al bloqueo; y que la etiqueta de la llave sea distinta en cada intento (por ejemplo con la fecha).
- código (desde `bastion/src/`): `Bastion.Server.Application/Accounts/TwoFactor/TwoFactorVerifier.cs:39-40, 141-158`; `TwoFactorSettingsService.cs:68-77, 170-175`; `Bastion.Domain/Accounts/LockoutPolicy.cs:7-27`; `Bastion.Server.Adapters/Security/TotpTwoFactorProvider.cs:92-98`.
- relacionado: [[T-124j-huecos-aclarar-los-mensajes-menores-de|T-124j]] (entradas viejas en la app), [[D-342j-los-codigos-equivocados-del-segundo-factor|D-342j]].
- avance (2026-12-31, cotejado leyendo el código): con el PR Arclyne/bastion#125, fusionado el 2027-01-02, la contraseña correcta que se pide al empezar borra los errores, así que equivocarse nueve veces al activar ya no bloquea. Solo bloquea si además hay fallos de otro equipo, y entonces cierra las sesiones ([[D-362j-bloquearse-con-codigos-en-ajustes-tambien|D-362j]]). Falta que la etiqueta de la llave cambie en cada intento.
- hecho cuando: equivocarse al probar el código al activar nunca bloquea la cuenta
- bloqueada por: nada

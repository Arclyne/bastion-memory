---
tipo: tarea
id: T-217j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-217j · Huecos 2: sugerir revisar la hora cuando ningún código coincide
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/23-cuenta-limites.md`, H5c); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, poco probable (los teléfonos suelen sincronizar la hora; si se desfasa el reloj del servidor, falla a todos)
- qué pasa: el código de la app se acepta con medio minuto de margen hacia cada lado. Con el reloj del teléfono (o del servidor) desfasado un minuto o más, ningún código coincide: el jugador lee «Ese código no es el correcto. Revísalo en tu app.», al tercero «Se acabaron los intentos. Empieza de nuevo.», y suma al bloqueo. Ningún texto menciona la hora y hoy no hay otra vía de entrada.
- propuesta (Claude eligió, sin aprobar): agregar al texto del código incorrecto «Si sigue fallando, revisa que la hora de tu teléfono esté en automático».
- código (desde `bastion/src/`): `Bastion.Server.Adapters/Security/TotpTwoFactorProvider.cs:16-17, 104-106`; `Bastion.Server.Application/Accounts/TwoFactor/TwoFactorVerifier.cs:141-158`; `Bastion.Client/Screens/Login/LoginCodeViewModel.cs:245-246`.
- relacionado: [[T-100j-usar-y-quitar-el-segundo-factor|T-100j]] (código por correo, daría otra vía).
- con el PR #120 (segunda revisión, caso 27, rama del PR #120, confirmado por Fable): el jugador tiene salida (el código por correo), pero el texto sigue sin mencionar la hora.
- mismo origen que [[T-241j-huecos-2-que-un-salto-de|T-241j]] (segunda revisión, caso 35, confirmado por Fable): si el reloj del servidor se desfasa un minuto o más, ningún código de la app coincide para nadie (`TotpTwoFactorProvider.cs:16-17, 104-106`).
- hecho cuando: quien tiene la hora mal sabe que debe revisarla
- bloqueada por: nada

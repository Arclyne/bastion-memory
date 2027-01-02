---
tipo: tarea
id: T-203j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-203j · Huecos 2: decir si la cuenta quedó creada cuando falla el registro
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/22-cuenta-caidas.md`, H2 y H3); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, poco probable
- qué pasa: todo error del servidor al registrarse muestra «Algo salió mal» con «Revisa tu correo antes de volver a intentarlo.», también cuando la base estaba caída desde el inicio y no se creó nada ni salió correo. Al revés, si la cuenta se creó pero el correo falló, el jugador solo lee «No pudimos enviarte el código. Pide otro.», sin saber que la cuenta ya existe y que puede volver después; «Más tarde» va al inicio de sesión sin aviso.
- qué pide el caso de uso: CU-02 EX-04 (error con identificador de incidencia, vuelve al paso 2), EX-05 (revisar el correo) y EX-06 paso 5 (decir que la cuenta existe pero el código no pudo enviarse).
- propuesta (Claude eligió, sin aprobar): que el servidor distinga «no se creó nada» de «la cuenta existe», y un texto para cada caso.
- código (desde `bastion/src/`): `Bastion.Server.Application/Registrations/AccountRegistrationService.cs:79-94, 191-204, 405-426`; `Bastion.Server.Adapters/Persistence/UnitOfWork.cs:124-143`; `Bastion.Client/Screens/Registration/RegistrationViewModel.cs:838-847`; `EmailVerificationViewModel.cs:181-191`.
- relacionado: [[T-119j-huecos-aclarar-los-mensajes-menores-de|T-119j]] (falla justo después de crear la cuenta), [[T-199j-huecos-2-decir-que-solo-sirve|T-199j]].
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#123, fusionado el 2027-01-02: si la cuenta se creó y falló el correo, lo dice y ofrece reenviar. Falta: cualquier otro error del servidor manda a revisar un correo que quizá no salió.
- hecho cuando: tras una falla al registrarse, el jugador sabe si tiene cuenta y qué hacer
- bloqueada por: nada

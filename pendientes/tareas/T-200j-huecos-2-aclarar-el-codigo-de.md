---
tipo: tarea
id: T-200j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-200j · Huecos 2: aclarar el código de la app tras una respuesta perdida
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/19-cuenta-red.md`, H3); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, poco probable
- qué pasa: si se pierde la respuesta al verificar el código de la app, sale «Algo salió mal. Vuelve a intentarlo.» y el código sigue en el campo. Si era malo, el intento ya contó. Si era bueno, el paso quedó usado y la sesión creada: al repetir sale el texto falso «Se acabó el tiempo. Empieza de nuevo.» y luego «Ese código ya se usó. Espera a que tu app muestre uno nuevo.».
- sin comprobar: al empezar un paso nuevo se invalida el viejo y se agrega el nuevo en un solo guardado; el índice único `UX_VerificationCode_Current` no está en el modelo de EF, así que el orden depende de EF Core. Si chocaran, la excepción no se atrapa en el Host. Prueba en vivo propuesta (sin correr): iniciar sesión dos veces seguidas sin cancelar el primer paso.
- código (desde `bastion/src/`): `Bastion.Client/Screens/Login/LoginCodeViewModel.cs:212-216`; `Bastion.Server.Application/Accounts/TwoFactor/TwoFactorVerifier.cs:49-59, 95-101, 141-148`; `Bastion.Server.Adapters/Persistence/Repositories/VerificationCodeRepository.cs:32-35`; `Persistence/Configurations/VerificationCodeConfiguration.cs:19-26`; `Bastion.Server.Host/Accounts/AccountService.cs:112-149`; `database/02_create_tables.sql` (cerca de 186).
- relacionado: [[T-119j-huecos-aclarar-los-mensajes-menores-de|T-119j]] (cubre en parte el segundo mensaje), [[T-114j-huecos-preguntar-como-quedo-una-accion|T-114j]]. Si se aprueba el código por correo (PR #120), revisar si sigue igual.
- índice resuelto por lectura (segunda revisión, caso 26, Fable): el índice es filtrado por `Status = 'PENDING'` y no está en el modelo de EF, así que EF Core ordena el UPDATE (invalidar) antes del INSERT (nuevo paso) y no choca; aunque chocara, el guardado se revierte. Fable leyó el comparador de EF Core 10, pero dio de memoria los valores del enum: la prueba en vivo de arriba lo confirma. Lo único que queda es [[T-109j-cerrar-dos-huecos-del-paso-del|T-109j]] (dos inicios a la vez).
- cambia con el PR #120 (segunda revisión, caso 30, rama del PR #120, confirmado por Fable): el script 22 no toca el índice `UX_VerificationCode_Current`, y la respuesta perdida da «Algo salió mal» y luego «Se acabó el tiempo», ahora también con el código del correo (`database/22_add_email_codes.sql:48-63`; `TwoFactorVerifier.cs:261-268`).
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#122, fusionado el 2027-01-02: en Ajustes el juego consulta cómo quedó. Falta: al entrar, el primer aviso no dice que el código sí se aceptó.
- hecho cuando: tras una respuesta perdida el jugador entra o lee qué pasó, y se sabe si el índice choca
- bloqueada por: nada

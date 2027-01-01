---
tipo: tarea
id: T-215j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-215j · Huecos 2: mostrar el plazo del segundo factor en Ajustes
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/23-cuenta-limites.md`, H1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, común (para quien instala la app en ese momento)
- qué pasa: al activar o desactivar el segundo factor en Ajustes, el diálogo no muestra cuánto dura el paso (5 minutos); solo la pantalla del inicio de sesión lo muestra. Instalar la app puede tomar más, y entonces sale «Se acabó el tiempo. Empieza de nuevo.»; cada inicio crea una llave nueva y la entrada vieja queda en la app.
- qué piden los casos de uso: CU-05 y CU-06 paso 12 («mostrando el tiempo restante de vigencia»).
- propuesta (Claude eligió, sin aprobar): mostrar en el diálogo la hora de vencimiento o una cuenta regresiva, como en el inicio de sesión.
- código (desde `bastion/src/`): `Bastion.Client/Screens/MainMenu/Security/TwoFactorSettingsViewModel.cs:324-328, 405-410`; `Screens/Login/LoginCodeViewModel.cs:39-41` (para comparar); `Bastion.Server.Application/Accounts/TwoFactor/TwoFactorVerifier.cs:39-40, 51, 125-129`.
- relacionado: [[T-26j-pendientes-menores-del-segundo-factor|T-26j]] (cuenta regresiva), [[T-124j-huecos-aclarar-los-mensajes-menores-de|T-124j]] (entrada vieja en la app).
- avance (2026-12-31, cotejado leyendo el código): resuelta en el código del PR Arclyne/bastion#126, sin fusionar; borrar esta tarea cuando se fusione.
- hecho cuando: el diálogo de Ajustes dice cuánto tiempo queda para escribir el código
- bloqueada por: nada

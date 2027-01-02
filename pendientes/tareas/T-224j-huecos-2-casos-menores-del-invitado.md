---
tipo: tarea
id: T-224j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-224j · Huecos 2: casos menores del invitado en cuenta
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/25-cuenta-invitado.md`, H1, H2, H4 y H5); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja (la fecha de la suspensión, baja-media)
- la fecha de una suspensión se muestra una sola vez («Varios jugadores te reportaron. Podrás volver a iniciar sesión el {0}.»); al reintentar solo sale «Tu cuenta está suspendida y no puede iniciar sesión por ahora.», sin fecha (`Bastion.Server.Application/Accounts/Login/LoginService.cs:183-196`; `Bastion.Client/Screens/Login/LoginViewModel.cs:270-284`).
- el aviso de entrada dice «La cuenta de invitado dura hasta que salgas o cierres el juego…» y no menciona que la sesión vence a las 24 h (`Screens/Login/LoginView.cs:284-293`; `Bastion.Domain/Sessions/Session.cs:7, 18`); lo que ve al vencer es [[T-112j-huecos-avisar-y-llevar-al-inicio|T-112j]].
- el invitado no tiene Ajustes y no puede cambiar el idioma sin salir y perder su cuenta; el servidor sí lo aceptaría (`Bastion.Server.Application/.../PreferredLanguageService.cs:33`; `MainMenuView.cs:370-383`).
- un cliente modificado que envíe «Guest#5» al iniciar sesión deja en la bitácora de accesos el id del invitado, aunque CU-01 FA-05 lo pide nulo (`LoginService.cs:66-69`).
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#121, fusionado el 2027-01-02: la fecha de la suspensión sale en cada intento; lo del invitado va en el #124. Falta: que el invitado cambie de idioma sin salir.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada

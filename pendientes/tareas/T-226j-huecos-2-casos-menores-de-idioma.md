---
tipo: tarea
id: T-226j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-226j · Huecos 2: casos menores de idioma
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/37-transversal-idioma.md`, H1, H2, H4, H6 y H7); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- al cambiar el idioma en Ajustes del menú, la sala abierta debajo conserva «{0} (tú)», el número de jugadores y el pie hasta el siguiente aviso; amigos no recarga al reabrir y sigue en el idioma anterior; las tarjetas de modo de la hoja de ajustes de sala tampoco cambian. El único que escucha el cambio es `Bastion.Client/Screens/Navigator.cs:283-284` (`Rooms/RoomSeatViewModel.cs:103`; `PrivateRoomViewModel.cs:755, 783-819`; `Friends/FriendsPanelViewModel.cs:213-226, 364, 383-384, 452`; `Rooms/Settings/OptionCardFactory.cs:49-52`). [[T-127j-huecos-avisar-bien-cuando-el-idioma|T-127j]] solo trata el aviso de guardado.
- al iniciar sesión, el idioma de la cuenta se guarda como idioma local del equipo, y el siguiente jugador ve el inicio en ese idioma; CU-07 RN-05 y CU-01 FA-03 dicen que es configuración local (`Screens/Login/LoginViewModel.cs:49-62, 364-383`; `LoginCodeViewModel.cs:235`; `Localization/LanguageService.cs:50-56`).
- el nombre sale «Bastión» en el título y «Bastion» en `TwoFactorCodeHint`, `RegistrationTermsText`, `RegistrationUnderAgeMessage`, `PlayerCardOpenLinkMessage` y el correo (`Bastion.Server.Adapters/Mail/VerificationEmailTexts.es-MX.resx:16, 21, 23`); el emisor de la app del teléfono en ASCII es defendible.
- `TwoFactorExpiryFormat` sigue con `{0:t}`, que según el sistema puede dar un espacio que la fuente no dibuja (`LoginCodeViewModel.cs:39-41`); es lo que quedó fuera de la [[D-307a-las-fechas-del-cliente-usan-el|D-307a]], que no nombra esta clave.
- por cálculo, sin ver en el juego: «Abandono» casi no cabe en la pestaña del historial (`History/MatchHistoryPanel.cs:18-25, 180-187`); «3 players in the room» se sale de la tarjeta de modo, común con 3 o más en la sala (`Rooms/Settings/OptionCardFactory.cs:11-16, 49-55`); «4 jugadores · 9×9» al límite.
- más con el PR #120 (segunda revisión, caso 30, rama del PR #120, confirmado por Fable): los correos nuevos repiten «Bastion» (`VerificationEmailTexts.es-MX.resx:26, 31, 41, 51`).
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#122, fusionado el 2027-01-02: el idioma de la cuenta ya no se guarda en el equipo. Falta: refrescar sala, amigos y tarjetas al cambiarlo, y «Bastion» sin acento.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada

---
tipo: tarea
id: T-246j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-246j · Huecos 2: avisar que los intentos del código son compartidos
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/28-correo-caidas-limites-sesion.md`, H5); un agente lo encontró y Fable lo confirmó leyendo la rama del PR #120 (`email-second-factor-code`, sin unir); no se probó en el juego.
- gravedad: media, poco probable (común para quien usa el correo porque la app le falla)
- qué pasa: los 3 intentos son del paso y compartidos entre la app y el correo ([[D-334j-la-app-y-el-correo-comparten|D-334j]]). El servidor manda los intentos restantes, pero el cliente no los muestra ([[D-296j-la-propuesta-de-mensajes-del-cliente|D-296j]]): tras dos fallos con la app, un código del correo mal escrito da «Se acabaron los intentos. Empieza de nuevo.» sin aviso. CU-01 FA-15 paso 3 pide mostrarlos: el caso de uso y la decisión chocan.
- propuesta (Claude eligió, sin aprobar): según [[D-352j-los-avisos-de-cuenta-no-dan|D-352j]].
- código (desde `wt-correo/src/`): `Bastion.Server.Application/Accounts/TwoFactor/TwoFactorVerifier.cs:100, 106, 160-164, 319-338`; `TwoFactorTranslator.cs:116-127`; `Bastion.Client/Screens/Login/LoginCodeViewModel.cs:383-399`.
- avance (José, 2026-12-29): descartada ([[D-352j-los-avisos-de-cuenta-no-dan|D-352j]]); solo queda corregir CU-01 FA-15 (T-276j).
- hecho cuando: el jugador no se queda sin intentos sin un aviso, y CU-01 FA-15 y la decisión dicen lo mismo
- bloqueada por: [[D-352j-los-avisos-de-cuenta-no-dan|D-352j]]. El PR Arclyne/bastion#120 ya está en main

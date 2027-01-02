---
tipo: tarea
id: T-232j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-232j · Huecos 2: avisar que actualice el juego cuando cambia la versión
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/32-transversal-reinicio.md`, H5); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, muy raro (cada vez que se actualice el servidor con clientes viejos)
- qué pasa: la versión del cliente se envía y se guarda en la sesión, pero nadie la compara. Con un contrato cambiado el jugador ve «Algo salió mal / Vuelve a intentarlo más tarde.» o «Se perdió la conexión», nunca que actualice el juego. Sin comprobar: un aviso de un tipo nuevo rompería el canal del cliente viejo y lo dejaría en el velo de «dar salida al aviso de conexión perdida del menú» (resuelta en el PR #122) en bucle.
- qué piden los casos de uso: CU-01, CU-02 y CU-03 EX-02 (avisar que se actualice).
- propuesta (Claude eligió, sin aprobar): que el servidor compare la versión al iniciar sesión, registrarse o entrar como invitado y responda un rechazo propio con el texto «Hay una versión nueva del juego. Actualízalo para seguir jugando.».
- código (desde `bastion/src/`): `Bastion.Client.Networking/Channels/DeviceIdentity.cs:22-26`; `Bastion.Domain/Sessions/Session.cs:21`; `Bastion.Server.Application/Sessions/SessionVerifier.cs:68-85`; `Bastion.Client.Networking/Channels/ServiceFailureTranslator.cs:14-21`.
- con el PR #120 (segunda revisión, caso 30, rama del PR #120, confirmado por Fable): un cliente nuevo contra un servidor viejo vería «Algo salió mal. Vuelve a intentarlo.» (`Channels/ServiceFailureTranslator.cs:18`; `LoginCodeViewModel.cs:313-317`); falta comprobar qué devuelve CoreWCF ante una operación desconocida.
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#122, fusionado el 2027-01-02: el servidor exige la versión 0.2.0 ([[D-351j-el-servidor-rechaza-los-juegos-con|D-351j]]). Falta: un juego nuevo contra un servidor viejo.
- hecho cuando: un cliente viejo lee que debe actualizar
- bloqueada por: nada

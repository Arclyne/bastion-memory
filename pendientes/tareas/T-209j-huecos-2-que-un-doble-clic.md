---
tipo: tarea
id: T-209j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-209j · Huecos 2: que un doble clic no cree la cuenta sin revisión
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/20-cuenta-repeticiones.md`, H1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego (falta medir si los dos botones se solapan en vertical).
- gravedad: media, poco probable
- qué pasa: en el paso de las reglas, «Siguiente» pasa a la revisión en el mismo clic y «Crear cuenta» aparece con la misma X y el mismo tamaño; un doble clic puede crear la cuenta sin que el jugador relea sus datos. Pasa también al volver desde «Cambiar» o tras un rechazo del servidor. Un error en el correo queda atrapado después ([[T-117j-huecos-caducar-las-cuentas-pendientes-de|T-117j]]).
- qué pide el caso de uso: CU-02 no pide revisión; es diseño del cliente, así que vale que la revisión cumpla su propósito.
- propuesta (Claude eligió, sin aprobar): ignorar clics en la pantalla de revisión durante un instante tras mostrarla, o poner «Crear cuenta» en otro lugar.
- código (desde `bastion/src/`): `Bastion.Client/Screens/Registration/RegistrationViewModel.cs:253, 324-357, 396-413, 777-793`; `RegistrationView.cs:105-124, 511-526`.
- relacionado: [[T-171j-huecos-2-que-cerrar-un-dialogo|T-171j]] (mismo patrón del segundo clic).
- avance (2026-12-30, cotejado leyendo el código): resuelta en el código del PR Arclyne/bastion#123, sin fusionar; borrar esta tarea cuando se fusione.
- hecho cuando: un doble clic en «Siguiente» nunca envía la cuenta
- bloqueada por: nada

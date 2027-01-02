---
tipo: decision
id: D-351j
fecha: 2026-12-29
autor: jose
estado: vigente
tema: red
---
# D-351j · El servidor rechaza los juegos con una versión anterior a la mínima
- Jose decidió (2026-12-29 y 2026-12-30): el servidor revisa la versión del juego al entrar con cuenta, al entrar como invitado y al crear la cuenta, antes de buscarla. Uno anterior a la 0.2.0 lee «Hay una versión nueva de Bastion. Instálala para poder jugar.» y el rechazo queda en el registro de accesos.
- en cada entrega que no sea compatible hay que subir dos números: la versión del juego y la mínima del servidor.
- los juegos anteriores a este cambio no conocen el aviso y muestran «Algo salió mal».
- descartado: revisar la versión también en el paso del apodo del registro, porque cambiaba más datos del contrato.
- dónde vive: PR Arclyne/bastion#122 y PR Arclyne/bastion#123, fusionados el 2027-01-02; script 25. Detalle en `bastion2.0/context/revision-inicio-de-sesion/14-lote-10-mensajes.md` y `revision-crear-cuenta/06-lote-4-codigo.md`.

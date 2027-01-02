---
tipo: tarea
id: T-129j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-129j · Huecos: aclarar los casos menores del perfil
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 3); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- si la sesión termina mientras edita, los cambios se pierden sin decirlo.
- una foto soltada mientras el editor carga o guarda se descarta, o queda pendiente sin verse.
- «Abre tu perfil otra vez para ver si se guardaron tus cambios.» seguido de «¿Descartar los cambios? Si sales ahora, no se guardan.»: después de ese aviso, cerrar debería cerrar sin preguntar.
- al editar desde la tarjeta no aparece «Perfil guardado».
- la tarjeta de otro jugador dice «Inténtalo de nuevo» sin botón «Reintentar»; CU-08 lo pide.
- «No se aplicó ningún cambio» después de que el servidor ya guardó (muy improbable).
- avance (2026-12-31, cotejado leyendo el código): en los PR Arclyne/bastion#127 y #128, fusionados el 2027-01-02, quedaron la foto soltada mientras carga, el aviso «Perfil guardado» desde la tarjeta, «Reintentar» en la tarjeta de otro y el aviso de que no se aplicó nada. Falta decir que se pierden los cambios si la sesión termina mientras se edita.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada

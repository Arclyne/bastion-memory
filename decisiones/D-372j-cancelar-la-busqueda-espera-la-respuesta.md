---
tipo: decision
id: D-372j
fecha: 2027-01-01
autor: jose
estado: vigente
tema: red
---
# D-372j · Cancelar la búsqueda espera la respuesta del servidor
- Jose eligió la opción A (2027-01-01): «Cancelar» y «Sigo aquí» esperan a que el servidor conteste, y se repiten hasta tres veces con dos segundos entre una y otra. Si ninguna llega, el panel o la pregunta se quedan abiertos.
- textos aprobados: «No pudimos cancelar la búsqueda. Inténtalo de nuevo.» y «No pudimos confirmar. Inténtalo de nuevo.»
- porqué: antes el panel se cerraba sin saber si el servidor te había sacado, y podía tocarte una clasificatoria después de irte.
- descartado: cerrar de inmediato y avisar si falló, y numerar cada búsqueda (cambian todos sus mensajes).
- cambia el contrato: las dos operaciones dejan de ser de un solo sentido y desaparece el aviso de «búsqueda cancelada». Hay que actualizar juntos el juego y el servidor.
- límite conocido: si el servidor te saca y su respuesta se pierde las tres veces, el panel sigue diciendo «En la cola» hasta que presionas «Cancelar» otra vez. Claude lo dedujo del código; no se provocó.
- dónde vive: el PR Arclyne/bastion#129, fusionado el 2027-01-02 (rama `match-search-cancel`). Detalle en `bastion2.0/context/revision-buscar-partida/05-lote-3-codigo.md`.

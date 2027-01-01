---
tipo: tarea
id: T-281j
fecha: 2026-12-31
autor: jose
estado: pendiente
grupo: construir
---
# T-281j · Que Enter conteste ¿Sigues ahí? y no el formulario de atrás
- visto en la revisión de CU-07 (Claude leyó el código; no se probó en el juego): si «¿Sigues ahí?» sale mientras hay una ventana con campos, Enter guarda la ventana de atrás en vez de contestar. Hay que presionar «Sigo aquí».
- gravedad: media; afecta a cualquier ventana con campos.
- se dejó para la revisión de CU-09.
- avance (2027-01-01, visto en el juego): resuelta en la rama local `match-search-form` de Jose, sin subir ([[D-371j-la-busqueda-de-partida-contesta-a|D-371j]]); borrar esta tarea cuando se fusione. Pasa lo mismo con «Conexión perdida»: ahí el teclado ya no llega a lo de atrás.
- hecho cuando: con «¿Sigues ahí?» en pantalla, el teclado solo la contesta a ella.
- bloqueada por: nada.

---
tipo: decision
id: D-371j
fecha: 2026-12-31
autor: jose
estado: vigente
tema: interfaz
---
# D-371j · La búsqueda de partida contesta a Enter y dice qué falló
- Jose aprobó (2026-12-31) los lotes 1 y 2 de la revisión de CU-09, con estos textos:
  - sin conexión al buscar: «No pudimos empezar la búsqueda. Revisa tu conexión a internet.»;
  - el servidor falló al buscar: «No pudimos empezar la búsqueda. Inténtalo de nuevo.»;
  - se perdió la respuesta: «Se perdió la conexión. Busca de nuevo.»;
  - se cortó mientras buscaba: «Se perdió la conexión y se canceló la búsqueda.»
- Enter presiona el botón principal de la ventana de buscar, de «¿Sigues ahí?» y de «Tienes una partida en curso». Con «Conexión perdida» encima, ni Enter ni Escape hacen nada.
- Claude eligió (sin aprobar uno por uno, vistos en el juego): medio segundo sin aceptar clics al abrir la ventana de buscar; Escape no cierra «¿Sigues ahí?»; el cursor regresa a su campo al cerrarse la última ventana.
- ojo: el último texto es cierto en todos los casos hasta que la búsqueda se recupere al reconectar (lote 5 de la misma propuesta). Por eso los lotes 2 a 5 van en el mismo PR.
- dónde vive: rama local `match-search-form` de Jose, con commit y sin subir; va después del PR Arclyne/bastion#128. Detalle en `bastion2.0/context/revision-buscar-partida/02-propuesta.md`.

---
tipo: decision
id: D-348j
fecha: 2026-12-29
autor: jose
estado: vigente
tema: red
---
# D-348j · Cada sesión tiene su canal de avisos y solo un equipo juega
- Jose decidió (2026-12-29, opción recomendada en el lote 8):
  - la misma cuenta puede estar abierta en dos equipos: los avisos personales llegan a los dos y los de la partida, la sala y la búsqueda, solo al equipo donde se juega;
  - si empieza a jugar en el otro equipo, el primero muestra «Sigues en otro dispositivo» y su sesión sigue abierta;
  - al cerrar una sesión (contraseña cambiada, bloqueo, sanción, vencimiento o salida) su canal se corta de inmediato.
- porqué: CU-01 permite varias sesiones y CU-19 una sola conexión por participante. Antes solo recibía avisos el último equipo conectado.
- descartado: una sola sesión por cuenta, que obligaba a cambiar el requisito.
- hay que actualizar juntos el servidor y el juego.
- dónde vive: PR Arclyne/bastion#122, fusionado el 2027-01-02. Detalle en `bastion2.0/context/revision-inicio-de-sesion/11-lote-8-dos-equipos.md`.

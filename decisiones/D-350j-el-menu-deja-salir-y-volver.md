---
tipo: decision
id: D-350j
fecha: 2026-12-29
autor: jose
estado: vigente
tema: interfaz
---
# D-350j · El menú deja salir y volver a la partida abierta
- Jose decidió (2026-12-29, «Sí, las recomendadas»):
  - «Conexión perdida» en el menú y «Volviendo a tu partida» tienen un botón «Cerrar sesión» («Salir» para el invitado) y el juego sigue reconectándose solo;
  - si hay una partida abierta en otro equipo, el menú muestra una tarjeta con «Volver a la partida», y buscar otra abre un aviso con la misma salida.
- a sabiendas: al salir sin conexión el servidor no se entera, y la sesión queda abierta ahí hasta que vence.
- descartado: parar al tercer intento con «Reintentar», y poner solo la tarjeta o solo el aviso.
- queda fuera: «Conexión perdida» dentro de la partida sigue sin botón.
- dónde vive: PR Arclyne/bastion#122, fusionado el 2027-01-02. Detalle en `bastion2.0/context/revision-inicio-de-sesion/13-lote-9-entrada-al-menu.md`.

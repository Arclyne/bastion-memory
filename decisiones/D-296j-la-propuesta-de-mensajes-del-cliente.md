---
tipo: decision
id: D-296j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: construir
---
# D-296j · La propuesta de mensajes del cliente queda aprobada
- sobre: [[T-98j-decir-menos-en-los-mensajes-del|T-98j]], segunda versión de la propuesta (después de [[D-295j-los-avisos-de-bloqueo-y-suspension|D-295j]]).
- Jose decidió (2026-12-09): a «¿Apruebas el resto de la propuesta para empezar el lote 1?» respondió «Sí, empieza». Con eso quedan aprobados:
  - el criterio: un mensaje dice qué pasó y qué puede hacer el jugador, sin piezas internas ni datos que sirvan para atacar, conserva lo que el jugador necesita para decidir y se lee natural;
  - los 57 textos propuestos en los dos idiomas y el aviso nuevo «Demasiados intentos»;
  - juntar los cuatro grupos (unirse con código, retar a un amigo, volver a la partida, cambio de contraseña);
  - dejar igual el aviso de cuenta cerrada y el bloqueo del segundo factor con sus minutos;
  - dejar para después el caso del correo ya registrado en el registro (pide cambiar CU-02).
- porqué: los mensajes de hoy nombran el servidor y las notificaciones, dicen si una solicitud llegó, cuántos intentos quedan y cuánto falta para que se levante un límite; eso no ayuda al jugador y sí a quien prueba el sistema. Fuentes en el documento: OWASP Authentication y Error Handling Cheat Sheets, Microsoft Learn «Error Messages».
- descartado: dejar los mensajes como están.
- dónde vive: `bastion2.0/context/revision-mensajes/propuesta-mensajes.md`; se aplica por lotes (1: redacción, 2: sin dato, 3: juntar, 4: `TooManyAttempts`), cada uno probado en el juego y con commit solo con OK de José.

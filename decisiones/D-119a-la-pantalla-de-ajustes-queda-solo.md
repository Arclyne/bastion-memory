---
tipo: decision
id: D-119a
fecha: 2026-11-29
autor: angel
estado: vigente
tema: interfaz
---
# D-119a · La pantalla de Ajustes queda solo con lo del alcance y la cuenta va primero
- Angel decidió (2026-11-29, al revisar el canvas): Ajustes (`GUI_Settings`, página «06 · Ajustes» del canvas de alta fidelidad, [[D-118a-los-prototipos-de-alta-fidelidad-sustituyen|D-118a]]) queda solo con lo del alcance:
  - Cuenta: tu cuenta con «Editar perfil» (CU-07), Contraseña (CU-04), Verificación en dos pasos (CU-05, CU-06) y Cerrar sesión (CU-01 RN-17, con el aviso de partida en curso).
  - Idioma: es-MX y en (CU-07, REQ D-21).
  - Fuera: cambiar el correo, sesiones activas (DES-04), silencios y bloqueos (DES-10), tablero 3D, audio, acerca de y la notación del tablero.
  - La verificación en dos pasos se dibuja como está en el código (Google Authenticator: contraseña → QR, clave y código; desactivar con contraseña y código), no con código por correo.
  - Por ahora solo se construye la sección Cuenta; con ella el diálogo de verificación en dos pasos deja de abrirse directo desde el menú principal.
  - Angel aprobó el prototipo salvo dos cosas que quedan para después: «Confirmar cada jugada» no es accesibilidad (T-34a) y el idioma debería ser un selector desplegable (T-35a).
- porqué: el canvas dibujaba cosas de casos que ya no están en el alcance; Angel pidió hacer la vista de Ajustes para meter ahí el segundo factor y quitar lo que sobra.
- Claude eligió (sin aprobar): quitar el paso de resumen del diálogo actual (la fila de Cuenta ya muestra el estado y el botón); que «Activar» y «Desactivar» lleven directo a la contraseña.
- descartado: las secciones y filas listadas como fuera.
- dónde vive: canvas https://claude.ai/artifact/JMdfC1XAcc8CrT2UE7M5AR, versión 1795986655-59cf, página «06 · Ajustes» (a01–a26 sin a12, a15, a18 ni a20). José no lo ha visto.

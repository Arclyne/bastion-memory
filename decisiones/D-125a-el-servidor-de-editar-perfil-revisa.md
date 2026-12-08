---
tipo: decision
id: D-125a
fecha: 2026-11-29
autor: angel
estado: vigente
tema: reglas
---
# D-125a · El servidor de editar perfil revisa icono y enlaces y reemplaza los enlaces
- Angel decidió (2026-11-29): seguir con CU-07 del lado del servidor y la conexión del cliente mientras se resolvía el marcador de CU-08 (D-138a).
- porqué: CU-07 no depende del marcador de CU-08.
- Claude eligió (sin aprobar):
  - endpoint nuevo `profiles` con `IProfileService`: `GetEditableProfile` (icono y enlaces propios, para llenar la pantalla) y `SaveProfile` (devuelve el perfil guardado, paso 13); CU-08 se agregará al mismo contrato;
  - un invitado no edita su perfil: se rechaza con `GuestAccount` (el actor de CU-07 es el Jugador registrado);
  - la lista de acortadores vive en `ProfilePolicy` y la usan cliente y servidor: bit.ly, buff.ly, cutt.ly, goo.gl, is.gd, ow.ly, rb.gy, rebrand.ly, shorturl.at, t.co, tiny.cc y tinyurl.com, también sus subdominios; los requisitos no nombran ninguno (RN-03);
  - una dirección válida es http o https con un dominio que tenga punto, de máximo 500 caracteres; reemplazado en parte por D-230a (2026-12-04): solo `https`, y la lista de acortadores se borró;
  - el rechazo dice qué enlaces fallaron por su posición (FA-04), y el servidor registra en Warn la versión del cliente y la dirección de red;
  - un formulario que llega sin datos se rechaza como `InvalidLinks`;
  - el idioma no se guarda aquí (D-123a), así que FA-05 no aplica en este contrato;
  - la pantalla se abre con «Editar perfil» en la fila de identidad de Ajustes › Cuenta (todavía no existe la tarjeta propia de CU-08);
  - los 32 iconos se dibujan como botones con su número mientras no haya dibujos;
  - un enlace vacío o mal escrito se marca en su campo al guardar, sin ir al servidor; cancelar con cambios pregunta antes (FA-06); al guardar, Ajustes muestra «Perfil guardado».
- dónde vive: rama `profile`, PR Arclyne/bastion#48 (955b77c, abierto) (`ProfilePolicy`, `ProfileEditService`, `IProfileService`, `ProfileService`, `ProfileClient`). Servidor: compila y pasan las 1,706 pruebas (Angel, 2026-11-29). Pantalla (`ProfileEditDialogView`, `ProfileEditViewModel`): compila; sus pruebas no se han corrido y no se ha abierto el juego.

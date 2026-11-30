---
tipo: decision
id: D-130a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: construir
---
# D-130a · El jugador elige uno de los 32 iconos o sube su foto
- Angel decidió (2026-11-29):
  - a CU-07 le faltan los dibujos de los avatares y poder subir una foto propia;
  - el jugador elige uno de los 32 iconos o sube su foto; la foto reemplaza al icono y puede volver a un icono cuando quiera; toda cuenta nace con el primer icono;
  - la foto se guarda en una carpeta del servidor y la base solo guarda el nombre del archivo;
  - Claude genera los dibujos de los 32 iconos;
  - todos pueden subir foto, también los menores, y se publica directo, sin revisión; «de momento se tratan igual» (Fable advirtió que REQ D-08 solo quita la revisión de los enlaces y que el juego admite jugadores desde 8 años; queda T-45a para reportar y quitar fotos).
- porqué: CU-07 RN-06 solo pide los 32 iconos, pero el modelo de datos de los requisitos todavía trae una tabla `Avatar` para una foto subida (Q-17a); Angel quiere la foto.
- Claude eligió (sin aprobar):
  - la foto se elige arrastrando un PNG o JPG a la ventana del juego mientras está abierta «Editar perfil» (`Window.FileDrop` de MonoGame; no hay diálogo de abrir archivo); un recuadro siempre visible lo explica;
  - el cliente recorta el cuadro central, la reduce a `ProfilePhotoPolicy.SidePixels`, le pone esquinas transparentes (sale redonda) y la manda como PNG; respeta la orientación EXIF de las fotos de celular; rechaza archivos de más de `PreparedPhoto.MaximumSourceByteCount` o que no puede abrir;
  - el servidor vuelve a revisar que sea PNG del tamaño esperado y de máximo `ProfilePhotoPolicy.MaximumByteCount`; inventa el nombre del archivo (un guid) y la base guarda solo ese nombre (`Account.PhotoFileName`, script 13); la carpeta es `ProfilePhotos:FolderPath` en appsettings;
  - al subir, primero se guarda el nombre en la base y luego el archivo; si el archivo falla, la cuenta vuelve a la foto anterior; la foto vieja se borra al final y si no se puede borrar solo se anota en el log (quedan huérfanas, T-45a);
  - la foto y el icono se cambian junto con «Guardar»: elegir un icono quita la foto; «Quitar foto» hace lo mismo; si el perfil se guarda pero la foto falla, el aviso lo dice y la foto sigue pendiente;
  - el icono queda guardado aunque haya foto, así que quitar la foto muestra el icono otra vez;
  - `GetPhoto` sirve la foto por apodo (también a invitados) y los perfiles traen `PhotoId`, que cambia en cada subida; si el cliente no puede leer o decodificar una foto, muestra el icono;
  - el endpoint `profiles` acepta mensajes de hasta 512 KB en cliente y servidor;
  - 32 dibujos planos: peón, muro, bandera, torre, corona, escudo, estrella y flecha, en rojo, azul, verde y amarillo (`Content/Avatars`); por ahora solo se ven en editar perfil y en la tarjeta propia (T-46a).
- descartado: guardar la foto en la base; quitar los iconos.
- dónde vive: rama «profile-photo», PR Arclyne/bastion#50 (2ad84a0), fusionado en main 189bf86 (2026-11-30; las pruebas de main cfc35ae pasan, falta abrir el juego). Servidor: `ProfilePhotoPolicy`, `ProfilePhotoService`, `IProfilePhotoFolder`/`ProfilePhotoFolder`, `IProfileService.UploadPhoto`, `RemovePhoto`, `GetPhoto`, `database/13_add_profile_photo.sql`. Cliente: `ProfilePhotoViewModel`, `ProfilePhotoPreparer`, `PhotoSquareSampler`, `JpegOrientationReader`, `WindowPhotoDropSource`, `AvatarView`, `AvatarTextures`. Compila en Rider (2026-11-29); faltan las pruebas y abrir el juego. Falta cambiar CU-07 y CU-08 en requisitos-bastion (T-44a).

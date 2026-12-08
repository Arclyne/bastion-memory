---
tipo: decision
id: D-245a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: interfaz
---
# D-245a · El lobby y el ranking muestran el icono o la foto
- sobre: chip de identidad del menú principal y filas del ranking (CU-25 paso 5, D-130a, T-46a); reemplaza a D-104j.
- Angel decidió (2026-12-04): el chip de arriba a la izquierda y cada fila del ranking, también la propia, muestran el icono o la foto del jugador, no un círculo vacío. Eligió hacer solo esas dos pantallas; el resto de T-46a sigue pendiente.
- porqué: Angel tenía foto subida y solo se veía en su tarjeta. Las dos pantallas dibujaban un círculo fijo (`ShapeFactory.CreateAvatar`) y el ranking no traía icono ni foto. D-104j se decidió cuando `Account` no tenía icono; desde D-130a sí lo tiene.
- Claude eligió (sin aprobar):
  - `PlayerIdentity` (servidor) lleva `IconId` y `PhotoId`, llenados en `FromAccount`; así cualquier pantalla que ya recibe la identidad puede mostrarlos (sirve para lo que queda de T-46a);
  - `LeaderboardEntry` (contrato) suma `IconId` y `PhotoId`; en el cliente `RankingEntry` recibe un `PlayerAvatar` (icono + id de foto);
  - `ProfilePhotoCache` (cliente) pide la foto con `GetPhoto` y la guarda por `PhotoId` durante la sesión, así la misma foto no se pide dos veces; si falla, se muestra el icono y se vuelve a intentar la próxima vez;
  - `OwnAvatarViewModel` lee el icono y la foto propios con `GetEditableProfile` al entrar al menú y otra vez al guardar el perfil; el invitado no pide nada y ve el primer icono;
  - las filas del ranking cargan sus fotos una tras otra al terminar de cargar la página o la búsqueda; mientras tanto se ve el icono;
  - cada fila crea su propia textura de la foto; las de filas viejas no se liberan a mano (las recoge MonoGame). Si se nota en memoria, se pasa a guardar texturas en el caché.
- descartado: pedir la tarjeta completa (`GetProfile`) para el chip, porque calcula récords y partidas que el chip no usa.
- dónde vive: rama local `feature/avatar-lobby-ranking` en la nube sobre main 9ac7f47, sin commit; parche en `/mnt/project-files/avatar-lobby-ranking/avatar-lobby-ranking.patch` (21 archivos). Compila con 0 avisos nuevos y pasan las 2374 pruebas; también aplica y pasa encima del parche de D-243a. Sin probar en el juego (T-86a).

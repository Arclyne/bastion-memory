---
tipo: decision
id: D-309a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: interfaz
---
# D-309a · El botón Buscar partida lleva un peón y Ajustes muestra el avatar propio
- Angel decidió (2026-12-10): «haz todos los arreglos» de la prueba completa ([[T-103a-dibujar-el-avatar-en-sala-emparejamiento|T-103a]]): el cuadro del botón «Buscar partida» dibuja el peón blanco del prototipo (m02, `Content/Icons/pawn.png`, `IconCatalog.Pawn`) y la fila de Ajustes › Cuenta usa `AvatarView` ligado a `OwnAvatarViewModel`, como el chip (D-245a).
- porqué: cierra la parte de [[T-68a-pulir-textos-e-icono-vistos-en|T-68a]] del icono y la de Ajustes de [[T-46a-mostrar-el-icono-o-la-foto|T-46a]]/[[T-103a-dibujar-el-avatar-en-sala-emparejamiento|T-103a]]. Salas, tarjeta de emparejados, amigos e historial necesitan que los contratos traigan `IconId` y `PhotoId`: Angel eligió (2026-12-10) hacerlos en un segundo PR junto con el idioma y el apodo.
- Claude eligió (sin aprobar): dibujar el peón con Pillow a 52 px desde el SVG del prototipo.
- descartado: nada.
- dónde vive: rama `fix/full-playtest-findings` (encima de main 85211ed), commit 18e1e78, PR Arclyne/bastion#109 fusionado a main el 2026-12-10 (225cbcd); compila y pasan las 1,892 pruebas de Client.Tests; revisado en el juego en la nube; captura del menú con el peón y de Ajustes con el icono de pedro..

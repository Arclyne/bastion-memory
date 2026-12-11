---
tipo: decision
id: D-308a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: interfaz
---
# D-308a · Los lugares se escriben como ordinales y la tarjeta dice una partida en singular
- Angel decidió (2026-12-10): «haz todos los arreglos» de la prueba completa ([[T-102a-corregir-los-textos-vistos-en-la|T-102a]]): «Place 1» pasa a «1st place»/«1.er lugar» con `PlacementText` (Localization) y las claves `PlacementFirst`…`PlacementFourth`; se quita `MatchEndPlacementFormat` y los avisos de abandono reciben el lugar ya escrito («You take 2nd place…», «Quedas en 2.º lugar…»). La tarjeta usa `PlayerCardOneMatchSummaryFormat` («1 partida · …»). El botón de la tarjeta dice «Añadir amigo» (`PlayerCardAddFriend`). La ayuda de «Añadir amigo» se ajusta al ancho del panel y los placeholders de búsqueda de amigos y ranking dicen «Usuario o código». Las barras de desplazamiento de las listas (`ViewFactory.CreateScrollList` → `ScrollBarSkin`) toman la paleta y esconden el riel.
- porqué: son los textos vistos en la prueba: «1 partidas», «Place 1», «Añadir» sin objeto, textos cortados y la barra turquesa de Gum. El riel de Gum es una textura gris que se multiplica por el color, así que no puede quedar claro: se esconde.
- Claude eligió (sin aprobar): «1.er»/«3.er» (forma apocopada de la RAE) en vez de «1.º»; los colores de la barra (pulgar `BorderHover`, flechas `BorderStrong` con ícono `Body`).
- descartado: un formato numérico por idioma; acortar la ayuda de amigos.
- dónde vive: rama `fix/full-playtest-findings` (encima de main 85211ed), commit 533890e, PR Arclyne/bastion#109 fusionado a main el 2026-12-10 (225cbcd); compila y pasan las 1,892 pruebas de Client.Tests; revisado en el juego en la nube; tarjeta «1 partida · 0 % victorias», ayuda en dos líneas, placeholders completos, barras en la paleta..

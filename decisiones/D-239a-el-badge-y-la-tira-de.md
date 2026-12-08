---
tipo: decision
id: D-239a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: revision
---
# D-239a · El badge y la tira de avisos enlazan su propio texto y visibilidad
- sobre: revisión de clases que hacen poco (grupo E), D-161a, E-07
- Angel decidió (2026-12-04): se borran `BadgeBinding` y `NoticeBinding`, dos records idénticos que solo juntaban el nombre de la propiedad del texto y el de la visibilidad. `RoomNoticeStrip` recibe los dos nombres en su constructor. `CountBadge(countProperty, visibilityProperty)` enlaza su propia visibilidad, así que `MainMenuView` y `ConversationRowView` ya no repiten el `SetBinding`. En `MainMenuView`, cada badge se crea con `new` en `CreateRequestsBadge` y `CreateUnreadBadge`, y `PlaceOnPill(countBadge, pillRightOffset)` lo coloca sobre su píldora.
- porqué: los records existían solo para no pasar de tres parámetros (E-07). `BadgeBinding` nació en e68f4db para `CreateCountBadge`, y José le puso el constructor explícito en 705cefa. `NoticeBinding` es una copia de bc369c0 para el constructor de `RoomNoticeStrip`. D-161a quitó el límite a los constructores, y el método que queda en `MainMenuView` tiene dos parámetros, así que se cumple E-07 sin ningún DTO.
- descartado: juntarlos en un solo record compartido (quita el duplicado, pero deja un tipo que solo cuadra parámetros), y dejarlos como estaban.
- dónde vive: rama `verify-session-directly`, commit df4d3d4, fusionado en main con el PR #80 (2026-12-04), encima de D-238a. Compila con 0 avisos y pasan las 1,009 pruebas del cliente.

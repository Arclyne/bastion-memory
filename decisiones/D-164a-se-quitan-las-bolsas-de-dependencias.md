---
tipo: decision
id: D-164a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: revision
reglas: E-07
---
# D-164a · Se quitan las bolsas de dependencias del cliente
- sobre: D-161a, D-163a, D-044j
- Angel decidió (2026-12-03): los ViewModels del cliente y el `Navigator` reciben cada dependencia directo en su constructor. Se borran las 11 bolsas: `LoginServices`, `RegistrationServices`, `MainMenuServices`, `PrivateRoomServices`, `SettingsServices`, `MatchConnectionServices`, `ProfilePhotoTools`, `ChatClientSet`, `SocialClientSet`, `ChatContext` y `LocalServiceSet`, y en las pruebas `PhotoToolsSampleFactory`.
- porqué: igual que D-163a, existían solo por el límite de 3 parámetros. Dos usaban además una propiedad `required` para meter una cuarta dependencia por fuera del constructor (`PrivateRoomServices.Invitations`, `SettingsServices.PhotoTools`). `MatchDrawViewModel` recibía el cliente de notificaciones sin usarlo, y `FriendsPanelViewModel` recibía todo `LocalServiceSet` para usar solo el portapapeles y el reloj.
- Claude eligió (sin aprobar): no tocar los ViewModels hijos `required` de `MainMenuViewModel` ni `JoinedMatchViewModelSet`, porque son las partes de la pantalla que lee la vista, no dependencias (Angel lo vio en la propuesta y no lo pidió). `FriendsPanelViewModel` queda con 7 parámetros y `Navigator` con 8, porque reparten a sus hijos.
- descartado: dejar `ProfilePhotoTools` como par fijo; las tres pantallas de foto reciben ahora la fuente de fotos y el preparador por separado.
- dónde vive: PR Arclyne/bastion#65 (rama `remove-client-dependency-bags`), fusionado en main cc9f876 el 2026-12-03; también probado en el Mac. Compila sin errores ni advertencias de código; pasan las 2,313 pruebas (533 de dominio, 775 de servidor y 1,005 de cliente). No se abrió el juego.

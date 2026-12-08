---
tipo: decision
id: D-230a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: reglas
---
# D-230a · Los enlaces del perfil solo aceptan redes de una lista y se abren tras confirmar
- Angel decidió (2026-12-04): los enlaces del perfil solo aceptan dominios de redes sociales conocidas, en los mismos cuatro campos libres (sin un campo fijo por red, sin cambio en la base). En la tarjeta cada enlace se ve con el icono de la red y el nombre del canal o usuario (p. ej. «@pablotapias»), y al hacer clic se abre en el navegador.
- porqué: la tarjeta mostraba solo el dominio («youtube.com»), no decía qué red era y el clic no hacía nada (D-126a, T-39a). Aceptar cualquier dominio dejaba publicar cualquier sitio sin revisión.
- Claude eligió (sin aprobar):
  - la lista: Facebook, Instagram, Kick, TikTok, Twitch, X (x.com, twitter.com) y YouTube, con www. o m.; Angel quitó Discord (2026-12-04) porque sus enlaces son invitaciones, no perfiles;
  - un enlace de otro dominio se rechaza con `LinkDefect.UnlistedNetwork`, que reemplaza a `LinkDefect.Shortener`: la lista ya deja fuera a los acortadores, así que la lista de acortadores de D-125a se borra;
  - el nombre del canal es el primer tramo de la dirección; X, Instagram y TikTok lo muestran con «@»; YouTube solo lo toma si empieza con «@»; tramos como `watch`, `p`, `reel`, `videos` o `profile.php` no son nombre; un nombre con letras que la fuente no dibuja (D-107j) tampoco; sin nombre se muestra el de la red, y en el chip se corta a 24 caracteres con «...» (`LinkChipViewModel`);
  - un enlace guardado antes de este cambio que no es de la lista se sigue mostrando por su dominio, sin icono; al editar el perfil hay que corregirlo;
  - al hacer clic sale un aviso con la dirección completa (`Uri.AbsoluteUri`, que también es lo que se abre), «Abrir» y «Cancelar» (CU-08 FA-08, RN-05); el navegador lo abre un puerto inyectado (`IWebBrowser`), no el modelo de vista (T-39a);
  - los iconos de las redes son dibujos sencillos propios en `Content/Icons/`, no los logotipos oficiales.
- descartado: un campo fijo por red, como en la captura que mostró Angel (pedía script de base y rehacer la pantalla de editar); seguir aceptando cualquier dominio.
- cambia: CU-07 RN-03 de requisitos-bastion solo rechaza acortadores; ahora se rechaza todo lo que no esté en la lista. CU-08 RN-05 pide mostrar la dirección completa: se muestra en el aviso antes de abrir, y en la tarjeta va el nombre del canal.
- Angel decidió también (2026-12-04): solo se aceptan enlaces de perfil, para que nadie use un redireccionador de la propia red (`l.facebook.com/l.php?u=…`, `youtube.com/redirect?q=…`) para llevar a otro dominio.
  - Claude eligió (sin aprobar): solo el dominio exacto o con `www.`/`m.`; el primer tramo debe ser un nombre de 1 a 50 caracteres ASCII (letras, números, `.`, `_`, `-`) que no sea una palabra reservada (`redirect`, `l.php`, `watch`, `p`, `profile.php`…); YouTube y TikTok con «@»; lo que se muestra en el aviso y se abre es la dirección rearmada `https://dominio/nombre`, sin consulta, fragmento ni tramos extra; un enlace de la red que no es de perfil se rechaza con `LinkDefect.NotProfileLink` («Pega el enlace de tu perfil o canal…»). Los perfiles de Facebook por número (`profile.php?id=`) dejan de aceptarse.
- Angel decidió también (2026-12-04): solo se acepta `https`; un enlace `http` se rechaza con `LinkDefect.NotWebAddress`. Esto reemplaza el «http o https» de D-125a.
  - porqué: SonarCloud marcó la dirección `http` de una prueba (S5332). Las siete redes de la lista solo sirven por `https`, y como la dirección se rearma con `https://`, aceptar `http` solo dejaba pasar algo que de todos modos se cambiaba.
  - Claude eligió (sin aprobar): `IWebBrowser.Open` recibe un `Uri` en vez de texto, y `SystemWebBrowser` se niega a abrir lo que no sea una dirección absoluta `https` (Qodana marcó `Process.Start` como posible inyección de comandos); `IsBareName` usa el patrón `name.Length is > 0 and <= MaximumNameLength`, como pidió Qodana.
  - avisos de Qodana que se quedan: el `foreach` de `FindListedDomain` no pasa a LINQ porque devuelve en cuanto encuentra el dominio (D-188a); el constructor de `FakeWebBrowser` se queda porque las propiedades se asignan en el constructor (D-017j, D-211a).
  - Angel decidió (2026-12-04): con la guarda, Qodana sigue marcando `Process.Start` de `SystemWebBrowser` como inyección de comandos (su análisis de flujo no toma la validación como limpieza). No se cambia nada y el aviso entra a la línea base de Qodana cuando se renueve después del merge (D-229a); la regla sigue activa, como en D-218a.
    - porqué: solo se abre una dirección absoluta `https` rearmada con un dominio de la lista y un nombre de letras, números, `.`, `_` y `-`; no hay texto del jugador que llegue sin revisar.
    - descartado: excluir la regla para ese archivo en `qodana.yaml`; dejar el aviso abierto sin decidir.
  - Angel decidió (2026-12-04): el navegador solo abre perfiles ya validados. `IWebBrowser.Open` recibe un `SocialProfileLink` en vez de un `Uri`, y su constructor es `internal`, así que solo `SocialNetworkCatalog` lo crea; `SystemWebBrowser` abre `SocialProfileLink.Address` (siempre la dirección rearmada) y ya no lleva su propia guarda de `https`. `LinkChipViewModel` guarda el `Lookup<SocialProfileLink>` y el aviso lo pasa tal cual.
    - porqué: antes el puerto aceptaba cualquier `https` y la revisión de dominio y nombre vivía en el modelo de vista; otro llamador podía abrir lo que fuera. Ahora el tipo es la prueba.
    - Qodana sigue marcando la inyección en `SystemWebBrowser` (commit 6bbf617), como se esperaba: queda en la línea base según la decisión de arriba.
- revisión del asesor (Fable 5.2): pidió acotar el nombre del canal, filtrar los caracteres fuera de la fuente, no tomar `watch`/`p`/invitaciones como nombre, abrir y mostrar `AbsoluteUri`, y no deshabilitar el botón que cubre el chip; todo se aplicó. No se comprobó si Gum parte una dirección de 500 caracteres sin espacios en el aviso (T-84a).
- dónde vive: rama `profile-social-links` (6bbf617 sobre main ef6c89e), PR Arclyne/bastion#79, mergeado por Angel el 2026-12-04 (a5b197b en main). Dominio `SocialNetwork`, `SocialNetworkCatalog`, `SocialProfileLink`, `ProfilePolicy.FindLinkDefect`; cliente `IWebBrowser`, `SystemWebBrowser`, `OpenLinkDialogViewModel`, `OpenLinkDialogView`, `SocialNetworkIconView`, `LinkChipViewModel`, `IconCatalog.GetSocialNetwork` y `Content/Icons/social_*.png`. Compila y pasan las 2,348 pruebas (2026-12-04, en la nube); nadie ha abierto el juego (T-84a). Cumple T-39a.

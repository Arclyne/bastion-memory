---
tipo: tarea
id: T-267j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-267j · Huecos 2: explicar por qué se rechaza un enlace de perfil
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/48-perfil-limites.md`, H3 y nuevo); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, común en Facebook
- qué pasa: rechazar `facebook.com/profile.php?id=…` es decisión ([[D-230a-los-enlaces-del-perfil-solo-aceptan|D-230a]]), pero el jugador que pega su perfil real recibe «Pega el enlace de tu perfil o canal, por ejemplo https://www.youtube.com/@tucanal.», igual que con `youtube.com/channel/…`; `youtu.be` recibe «Solo se aceptan enlaces de Facebook, Instagram, Kick, TikTok, Twitch, X y YouTube.». Solo valen el dominio exacto, `www.` y `m.`, así que `es-la.facebook.com` (habitual en México), `web.facebook.com`, `vm.tiktok.com` y `mobile.twitter.com` reciben ese mismo texto aunque sean de esas redes. Al revés, `facebook.com/groups/x` se acepta como la cuenta «groups» (igual `people`, `pages`, `events`).
- propuesta (Claude eligió, sin aprobar): aceptar subdominios de idioma y web de cada red; rechazar las rutas reservadas; y decir qué forma de enlace falta («Usa el enlace con tu nombre de usuario, por ejemplo facebook.com/tunombre»).
- código (desde `bastion/src/`): `Bastion.Domain/Profiles/SocialNetworkCatalog.cs:28-39, 47-73`; claves `ProfileEditLinkNotProfileLink` y `ProfileEditLinkUnlistedNetwork`.
- hecho cuando: un enlace de perfil real de cada red se acepta o el texto dice exactamente qué cambiar
- bloqueada por: nada

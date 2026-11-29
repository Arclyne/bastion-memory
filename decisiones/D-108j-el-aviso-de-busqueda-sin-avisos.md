---
tipo: decision
id: D-108j
fecha: 2026-11-28
autor: jose
estado: vigente
tema: interfaz
---
# D-108j · El aviso de búsqueda sin avisos conectados pide reintentar
- Jose decidió (2026-11-28):
  - Si alguien busca partida antes de que se conecte el canal de avisos, el servidor la rechaza con `NotificationsUnavailable`. El cliente dice «Los avisos aún no están conectados. Inténtalo en un momento.», como ya hacía la sala privada.
  - Basta con el texto: «Buscar partida» sigue activo mientras el menú conecta los avisos.
- porqué: el aviso anterior pedía volver a iniciar sesión, y no hace falta. El canal se conecta solo en unos segundos y, si se cae, el menú se reconecta.
- descartado: desactivar «Buscar partida» hasta que se conecten los avisos, que pedía un cambio entre `MainMenuViewModel` y `MatchSearchViewModel`.
- dónde vive: PR Arclyne/bastion#43, texto `MatchSearchNotificationsUnavailable` (CU-09).

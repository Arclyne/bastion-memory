---
tipo: decision
id: D-299j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: construir
---
# D-299j · El main local junta desconexión, bitácora y mensajes
- sobre: [[T-96j-decidir-la-partida-cuando-un-jugador|T-96j]] (PR Arclyne/bastion#89, rama `disconnection-outcome`), [[T-97j-quitar-de-la-bitacora-la-estructura|T-97j]] (PR #90, rama `safe-logging`) y [[T-98j-decir-menos-en-los-mensajes-del|T-98j]] (PR #91, rama `generic-client-messages`).
- Jose decidió (2026-12-09):
  - pidió revisar que las ramas de la bitácora segura y de la desconexión estuvieran bien fusionadas en su main local y respondió «Sí, fusiónalas». El main local quedó en 26a27e2 (`Merge branch 'disconnection-outcome'`), sin subir; el main de GitHub sigue en 5ce53f0.
  - la rama de mensajes salió de ese main local. Con el aviso de que el PR mostraría también los commits de #89 y #90, respondió «Sí, sube y abre el PR»: PR #91.
- porqué: probar en el juego la desconexión, la bitácora y los mensajes juntos antes de llevarlos a main; el lote 1 de mensajes cambia textos que agregó la desconexión.
- consecuencia: #91 se fusiona después de #89 y #90. Mientras tanto muestra 21 commits y 110 archivos; los suyos son los cuatro últimos.
- descartado: rehacer los lotes de mensajes sobre el main de GitHub (el lote 1 depende de textos de #89 y habría que volver a probarlo todo).

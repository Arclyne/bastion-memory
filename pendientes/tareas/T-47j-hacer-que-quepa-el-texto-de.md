---
tipo: tarea
id: T-47j
fecha: 2026-11-30
autor: jose
estado: pendiente
grupo: interfaz
---
# T-47j · Hacer que quepa el texto de ayuda de la búsqueda del ranking
- porqué: en la prueba en vivo sobre main 189bf86 (2026-11-30, José), la búsqueda del ranking (CU-25) mostraba «Nombre de usuario o código de a», cortado, también con la ventana maximizada, porque el panel tiene ancho fijo. Es el texto de `LeaderboardSearchPlaceholder` que trajo D-122a, que dejó sin comprobar si cabía.
- hecho cuando: el texto de ayuda de la búsqueda del ranking se lee completo en es-MX y en-US; se revisa también `FriendsSearchPlaceholder` (mismo texto, en Amigos), que no se abrió en la prueba.
- bloqueada por: nada; falta decidir si se acorta el texto o se ensancha el campo.

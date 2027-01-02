---
tipo: tarea
id: T-127j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-127j · Huecos: avisar bien cuando el idioma no se guarda en la cuenta
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 3); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: si falla, dice «No pudimos guardarlo en tu cuenta. Este equipo lo usa de todos modos.», pero al volver a entrar se aplica el idioma de la cuenta. El aviso se borra al reabrir Ajustes, y dos cambios seguidos con la red lenta pueden dejar la cuenta con el primero sin ningún aviso.
- propuesta (Claude eligió, sin aprobar): con falla segura, «No pudimos guardarlo en tu cuenta. Este equipo lo usa hasta que vuelvas a iniciar sesión. Cambia a otro idioma y regresa a este para intentarlo de nuevo.»; con corte de conexión, depende de la pregunta (propuesta: «No sabemos si se guardó en tu cuenta. Si al volver a entrar ves otro idioma, cámbialo aquí otra vez.»).
- relacionado: [[D-316a-ajustes-tiene-la-seccion-idioma-y|D-316a]].
- hecho cuando: el jugador sabe si su idioma quedó en la cuenta y cómo reintentar
- bloqueada por: [[Q-27j-huecos-reabrir-los-mensajes-genericos-para|Q-27j]] (solo el texto del corte)

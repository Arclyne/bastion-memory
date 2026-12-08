---
tipo: tarea
id: T-85a
fecha: 2026-12-04
autor: angel
estado: pendiente
grupo: ahora
---
# T-85a · Hacer que el primer clic en la ventana del juego llegue al control
- porqué: Angel vio (2026-12-04) que al pegar su usuario en el inicio de sesión no entra a la primera. Causa probable, sin probar en el juego: en macOS el clic que activa una ventana inactiva no le llega al juego. SDL2 lo descarta por omisión (`SDL_MOUSE_FOCUS_CLICKTHROUGH` en 0) y MonoGame 3.8.5.1 no cambia esa pista (`SDLGameWindow` solo pone `SDL_VIDEO_MINIMIZE_ON_FOCUS_LOSS` y `SDL_JOYSTICK_ALLOW_BACKGROUND_EVENTS`). Al venir de otra app con el texto copiado, el clic en el campo solo activa la ventana, el campo no toma el foco y Gum no le entrega el Cmd+V. Ya se había visto con computer use el 2026-11-30: «el primer clic en una ventana inactiva solo la activa». El pegado de Gum (`TextBox.HandlePaste`, TextCopy) es síncrono y no es la causa.
- Claude eligió (sin aprobar): poner la pista `SDL_MOUSE_FOCUS_CLICKTHROUGH=1` con `SDL_SetHint` desde `Bastion.Client/Platform`, solo en macOS, antes de crear la ventana; afecta a todo clic que activa la ventana, no solo al inicio de sesión.
- hecho cuando: viniendo de otra app con el usuario copiado, un clic en el campo y Cmd+V lo pegan a la primera; un clic en un botón con la ventana inactiva lo pulsa.
- bloqueada por: que Angel confirme que antes de pegar viene de otra ventana y apruebe el arreglo.

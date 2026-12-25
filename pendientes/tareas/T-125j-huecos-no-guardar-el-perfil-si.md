---
tipo: tarea
id: T-125j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-125j · Huecos: no guardar el perfil si no se pudo cargar
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 3); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta
- qué pasa: si «Editar perfil» no carga, el formulario se queda con valores por omisión (icono 1, sin enlaces) o con una copia vieja que parece la actual; «Guardar» sigue activo y el servidor reemplaza el icono y todos los enlaces.
- propuesta (Claude eligió, sin aprobar): no dejar guardar y decir «No pudimos cargar tu perfil. Cierra esta ventana y ábrela otra vez antes de cambiar algo.»
- código (desde `bastion/src/`): `Bastion.Client/Screens/MainMenu/Settings/ProfileEditViewModel.cs:142, 165-183, 233-249`; `Bastion.Server.Application/Profiles/ProfileEditService.cs:117-130`.
- hecho cuando: una carga fallida no puede borrar el perfil real
- bloqueada por: nada

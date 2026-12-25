---
tipo: tarea
id: T-272j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-272j · Huecos 2: no pisar el perfil guardado desde otro equipo
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/50-perfil-concurrencia-estado-salidas.md`, H1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, muy raro (la misma cuenta abierta en dos equipos)
- qué pasa: el editor de perfil lee el perfil solo al abrirse y al guardar manda icono y todos los enlaces; el servidor borra y reescribe todo sin comparar versión. Si un equipo tenía el editor abierto mientras el otro guardaba, al guardar borra esos enlaces y ese icono sin aviso. Si el editor viejo tenía foto, elegir icono quita la foto nueva del otro equipo; si no tenía, la foto nueva sigue y aun así dice «Perfil guardado. Los demás ya ven tu icono y tus enlaces.».
- propuesta (Claude eligió, sin aprobar): guardar con la versión del perfil que se leyó; si cambió entretanto, no guardar y decir «Tu perfil cambió desde otro equipo. Revisa los cambios y vuelve a guardar.», recargando el editor.
- código (desde `bastion/src/`): `Bastion.Client/Screens/MainMenu/Settings/ProfileEditViewModel.cs:149-153, 244-249, 401-406`; `Settings/ProfilePhotoViewModel.cs:146-152`; `Settings/SettingsViewModel.cs:291-295`; `Bastion.Server.Application/Profiles/ProfileEditService.cs:117-130`; `Profiles/ProfilePhotoService.cs:57-73`.
- relacionado: [[T-125j-huecos-no-guardar-el-perfil-si|T-125j]] (misma raíz con la carga fallida).
- hecho cuando: un guardado hecho con datos viejos nunca borra lo que se guardó después en otro equipo
- bloqueada por: nada

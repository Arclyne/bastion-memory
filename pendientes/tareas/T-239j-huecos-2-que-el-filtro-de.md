---
tipo: tarea
id: T-239j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-239j · Huecos 2: que el filtro de palabras vea variantes y enlaces
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/36-transversal-moderacion.md`, H1 y N2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, común si alguien lo intenta; en el apodo pesa más porque no se puede cambiar
- qué pasa: el filtro busca el término rodeado de espacios, así que solo detecta la palabra completa; quita mayúsculas y acentos, pero pasan «SoyTonto», «Admin1», «t0nt0», «t o n t o» y los plurales. Se filtran los tres chats y el apodo al registrarse; los enlaces del perfil no pasan por el filtro. La lista son 8 términos de prueba y la columna `Language` no se usa (más estricto que CU-20 paso 11, sin daño). Angel también vio que «idiotas» pasa, y lo dejó fuera de la [[D-317a-el-registro-revisa-el-apodo-en|D-317a]].
- propuesta (Claude eligió, sin aprobar): según [[Q-41j-huecos-2-que-tan-estricto-debe|Q-41j]]; además, pasar los enlaces del perfil por el filtro.
- código (desde `bastion/src/`): `Bastion.Domain/Chat/ChatWordFilter.cs:13-59`; `Bastion.Server.Application/Chat/ChatModerator.cs:21-43`; `AccountRegistrationService.cs:107, 191, 287-291`; `ProfileEditService.cs:104-107`; `bastion/database/03_insert_test_data.sql:57-65`.
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#123, fusionado el 2027-01-02: el apodo ([[D-354j-el-filtro-de-apodos-reconoce-la|D-354j]]). Falta: los chats y los enlaces del perfil.
- hecho cuando: el filtro aplica la regla que decida el equipo en chats, apodo y enlaces
- bloqueada por: [[Q-41j-huecos-2-que-tan-estricto-debe|Q-41j]]

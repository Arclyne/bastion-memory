---
tipo: tarea
id: T-256j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-256j · Huecos 2: casos menores de sanciones en lo social
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/44-social-sanciones.md`, H3 y H4); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- un amigo baneado sigue en la lista para siempre, sin marca, y ocupa uno de los 100 lugares; «Eliminar amigo» funciona. No se comprobó si pasa lo mismo con cuentas eliminadas (`Bastion.Server.Adapters/Persistence/Repositories/FriendshipRepository.cs:24-41, 71-75`; `Bastion.Server.Application/Friends/Requests/FriendRequestService.cs:69, 84, 124-125, 176-188`).
- la búsqueda oculta cuentas suspendidas y baneadas, aunque CU-21 paso 6 solo descarta las eliminadas; con el código exacto de un amigo suspendido sale «Nadie se llama «…»», que parece un código mal copiado. Misma raíz que [[T-240j-huecos-2-casos-menores-de-moderacion|T-240j]] (`Bastion.Server.Adapters/Persistence/ActivePlayerQuery.cs:13-15`; `AccountRepository.cs:66-84`; `Friends/Search/PlayerDirectory.cs:41-48`).
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada

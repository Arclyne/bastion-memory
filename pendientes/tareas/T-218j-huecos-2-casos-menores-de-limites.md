---
tipo: tarea
id: T-218j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-218j · Huecos 2: casos menores de límites en cuenta
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/23-cuenta-limites.md`, H4, H5a, H5b y H6); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- el cliente calcula la edad con la fecha local y el servidor con UTC; con una zona adelantada a UTC (en México no pasa) los datos de un menor viajan al servidor, contra CU-02 RN-13, y vuelve con «Algunas respuestas no se pueden usar. Revísalas, por favor.». Con más de 120 años dice «Revisa la fecha: no existe o es del futuro.» (`Bastion.Client/Screens/Registration/RegistrationViewModel.cs:538, 544-549, 747-752, 873-876`; `Bastion.Server.Host/Registrations/RegistrationService.cs:68, 159-162`).
- en el último minuto del bloqueo sale «Cuenta bloqueada por 1 minutos» y «Inténtalo de nuevo en 1 minutos.»; D-295j y D-296j no tratan el singular (`Bastion.Domain/Accounts/Account.cs:226-233`; `Strings*.resx` claves `LoginAccountLockedTitleFormat` y `TwoFactorAccountLockedFormat`).
- el apodo solo acepta las letras con acento ÁÉÍÓÚÜÑ; una «ç» o «à» se rechaza con «Usa de 3 a 30 letras, números o _.» (`Bastion.Domain/Accounts/AccountPolicy.cs:25`).
- por cálculo, un apodo de 30 letras no cabe en las columnas del panel de partida (150 px) ni del versus (180 px), y no hay recorte; falta verlo en el juego (`Bastion.Client/Screens/Matches/MatchPlayersPanel.cs:25, 70-77`; `Versus/VersusView.cs:17, 101-108`).
- más lugares (segunda revisión, caso 43, plausible según Fable, sin comprobar): el apodo tampoco tiene ancho en el aviso emergente de solicitud (quedan unos 224 px para «{0} quiere ser tu amigo») ni en las filas de solicitudes, búsqueda y amigos (`Screens/MainMenu/Friends/Requests/FriendRequestToast.cs:13-18, 42-67`; `FriendRequestRowView.cs:44-46`). Prueba: una cuenta con apodo de 30 «W» envía una solicitud.
- también en la tarjeta de perfil (segunda revisión, caso 48, confirmado por Fable por cálculo): un apodo de 30 no cabe en los 372 px del encabezado y «Ganó {0}» va en una columna de 150 px (`Screens/MainMenu/Profile/PlayerCardView.cs:49, 103-105, 372-375`).
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#122, fusionado el 2027-01-02: «1 minuto» en singular. Falta: la edad con la fecha local, las letras ç y à, y los anchos para apodos de 30.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada

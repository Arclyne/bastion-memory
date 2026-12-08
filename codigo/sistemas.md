---
tipo: sistemas
verificado: 2026-11-17 (estructura y nombres de Arclyne/bastion@6dfb198; ningún proyecto se leyó entero; dependencias de los .csproj; lo marcado «journal» viene del journal de José del 2026-11-11 sin comprobar); 2026-11-29 (Claude de Angel: nombres de espacios y tipos en main b3b1275 tras los PR #42, #43 y #44; no se leyó el código); 2026-11-30 (Claude de Angel: nombres de tipos y scripts en main cfc35ae tras los PR #47 a #51; compila y pasan las pruebas; no se leyó el código); 2026-11-30 noche (scripts de main b424d0b tras los PR #52 a #61; no se compiló); 2026-12-08 (Claude de Angel: nombres de tipos y scripts en main d5ef255 tras los PR #79 a #86; no se compiló ni se leyó el código)
---
# Sistemas del código

Qué hace cada proyecto y cómo se conectan. Tipos, métodos, operaciones, tablas y paquetes: [[mapa-codigo]]. Números: [[valores]]. Correspondencia con el SAD: [[arquitectura]]. Si esta nota no coincide con el código, gana el código.

Dependencias: `Bastion.Server.Application → Bastion.Domain` · `Bastion.Server.Adapters → Bastion.Domain, Bastion.Server.Application` · `Bastion.Server.Host → Bastion.Contracts, Bastion.Server.Application, Bastion.Server.Adapters` · `Bastion.Client.Networking → Bastion.Contracts` · `Bastion.Client → Bastion.Client.Networking, Bastion.Domain`.

## Bastion.Domain
Entidades y reglas del juego sin dependencias externas: cuentas y bloqueo por intentos, partida y tablero (peones, muros, turnos), emparejamiento, salas, amigos, chat, moderación, sesiones y estadísticas por modo. Las reglas viven en clases `*Policy` (R-07). Las expresiones regulares se crean con `TextPattern.Create` (R-08). El invitado y su nombre visible viven en `GuestPolicy` (CU-03).

## Bastion.Server.Application
Casos de uso del servidor y sus puertos: servicios (`LoginService`, `MatchSearchService`, `RoomRegistry`, `LobbyChatService`, `PrivateChatService`…); las búsquedas de jugadores y el código de amigo viven en `PlayerDirectory` (D-244a) e interfaces `I…Repository` e `I…Service` que implementan los adaptadores. Excepciones de aplicación por cada rechazo.

## Bastion.Server.Adapters
Implementa los puertos: EF Core sobre SQL Server (`Persistence`, configuraciones por entidad, repositorios), seguridad (`PasswordHasher`, `SessionTokenGenerator`, y para el segundo factor `AesGcmSecretProtector` y `Base32Encoder`), correo con MailKit (`Mail`, D-111j), código de sala (`RoomCodeGenerator`) y orden de turnos (`TurnOrderShuffler`). Las fotos de perfil se guardan en una carpeta del servidor (`ProfilePhotoFolder`, D-130a). Los errores de la base se traducen en un solo lugar (R-36, R-37).

## Bastion.Server.Host
Arranque del servidor y raíz de composición. Servicios CoreWCF sobre net.tcp que traducen contratos a llamadas de aplicación y fallas tipadas. Configuración en `appsettings.json` (`appsettings.Server.NetTcpPort`).

## Bastion.Contracts
Contratos de servicio y DTO compartidos por cliente y servidor (netstandard2.0). Rutas y puertos en `ServiceEndpoints`.

## Bastion.Client.Networking
Clientes de cada servicio, apertura y cierre de canales (`ChannelLifecycle`), sesión y notificaciones del servidor. Traduce contratos a tipos del cliente.

## Bastion.Client
El juego: MonoGame DesktopGL con Gum. Pantallas en `Screens` (inicio de sesión, registro, menú, chat, amigos, ranking, perfil, historial, salas, ajustes, reportes, partida con escena 3D), controles propios en `Controls` (entre ellos `CheckField`, `StepDots`, `RevealToggle`, `AvatarView`), tema en `Theme` (el fondo de la entrada en `EntranceArt`, `EntranceBackdrop` y `EntranceMetrics`, D-252a), idiomas en `Localization`. `SceneModelCatalog` carga los modelos 3D una vez para la partida (`BoardScene`) y la entrada (`EntranceScene`). Las fotos de perfil se piden una vez y se guardan en `ProfilePhotoCache` (D-245a). El navegador del sistema se abre por el puerto `IWebBrowser` (`SystemWebBrowser`, D-230a). Solo `BastionGame`, `GumScreenHost` y `GumClipboard` tocan los globales de Gum (journal).

## Pruebas
`Bastion.Client.Tests`, `Bastion.Server.Application.Tests` y `Bastion.Domain.Tests`: conteo de clases y pruebas en [[mapa-codigo]] (§ pruebas). Claude las corrió en main cfc35ae el 2026-11-30 y pasaron todas; ninguna toca SQL Server.

## Base de datos
Scripts de `database/` (crear base, tablas, datos de prueba y de demostración, amigos, mensajes privados, reloj de turno, llave del segundo factor, códigos de registro repetibles, quitar `PendingClose`, icono y enlaces del perfil, foto de perfil, números de invitado, reportes, recorte, sanciones vencidas y quitar motivos de cierre sin uso; del 01 al 18, y el 04 va antes del 05). EF Core se ajusta a ellos, sin migraciones (SAD ADR-005). Modelo: [[modelo-datos]].

## Código transversal
Código que no pertenece a un caso de uso. El verificador lo da por cubierto; un caso de uso se cita en su ficha (`diseno/casos/`).
TRANSVERSAL | arranque, navegación, controles, tema e idiomas del cliente | código: `Bastion.Client`, `Bastion.Client.Controls`, `Bastion.Client.Localization`, `Bastion.Client.Platform`, `Bastion.Client.Screens`, `Bastion.Client.Screens.MainMenu`, `Bastion.Client.Theme`
TRANSVERSAL | conexión, canales, sesión y notificaciones | código: `Bastion.Client.Networking`, `Bastion.Client.Networking.Channels`, `Bastion.Client.Networking.Notifications`, `Bastion.Client.Networking.Sessions`, `Bastion.Contracts`, `Bastion.Contracts.Notifications`, `Bastion.Contracts.Sessions`, `Bastion.Server.Host`, `Bastion.Server.Host.Common`, `Bastion.Server.Host.Sessions`, `Bastion.Server.Application.Sessions`, `Bastion.Server.Application.Security`, `Bastion.Server.Adapters.Security`, `Bastion.Domain.Sessions`
TRANSVERSAL | persistencia y piezas comunes | código: `Bastion.Server.Adapters`, `Bastion.Server.Adapters.Persistence`, `Bastion.Server.Adapters.Persistence.Configurations`, `Bastion.Server.Adapters.Persistence.Conversions`, `Bastion.Server.Adapters.Persistence.Repositories`, `Bastion.Server.Application.Common`, `Bastion.Domain.GameModes`, `Bastion.Domain.Text`, `Bastion.Domain.Common`, `Bastion.Server.Application.GameModes`

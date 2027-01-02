---
tipo: tarea
id: T-109a
fecha: 2026-12-21
autor: angel
estado: pendiente
grupo: construir
---
# T-109a · Que el servidor diga claro cuando no puede abrir su puerto
- porqué: el 2026-12-21 Angel arrancó `Bastion.Server.Host` desde Rider con otro servidor ya escuchando en `ServerSettings.NetTcpPort`. `app.Start()` (Program.cs) falló en `SocketConnectionListener.Bind()` y la última línea del registro fue un `FATAL` de `RoomInvitationExpiryService` con `Failure=OperationCanceled` (salida 134): la causa real, el puerto ocupado, quedó enterrada en la traza de arriba.
- hecho cuando: con el puerto ocupado, el registro dice en una línea que el puerto `NetTcpPort` ya está en uso, y los servicios en segundo plano cancelados por ese arranque fallido no se registran como `FATAL`. Probado contra la falla real (dos servidores a la vez).
- bloqueada por: nada. Claude no leyó todavía dónde se registra «BackgroundService failed» ni si `BackgroundServiceExceptionBehavior` se configura en el Host.

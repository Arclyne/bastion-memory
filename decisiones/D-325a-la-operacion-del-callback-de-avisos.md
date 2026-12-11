---
tipo: decision
id: D-325a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: estandar
---
# D-325a · La operación del callback de avisos se llama Notify
- sobre: [[D-315a-los-nombres-del-codigo-no-dicen|D-315a]], [[D-320a-las-pantallas-aplican-anuncian-agregan-o|D-320a]] (lo dejó fuera), T-108a (grupo 6)
- Angel decidió (2026-12-10): aplicar el grupo 6 de T-108a.
- porqué: «Receive» solo decía que la llamada llega al cliente. En el servidor se lee `Callback.Notify(notification)`, igual que `NotifyPlayer` y los `Notify…` del registro; en el cliente, `NotificationCallback.Notify` avisa a sus suscriptores.
- Claude eligió (sin aprobar), con Fable como asesor: `INotificationCallback.ReceiveNotification(Notification)` → `Notify(Notification)`. El XML doc del contrato se reescribió sin hablar de cliente, servidor ni canal dúplex. Pruebas: `FakeNotificationCallback.ReceivedNotifications` → `Notifications`; `ReceiveNotification_…` → `Notify_…`.
- descartado: `ShowNotification` (el callback no muestra, reparte); `HandleNotification` (§2.12.2 reserva Handle para manejadores de eventos); `TakeNotification` (Receive disfrazado).
- ojo: cambia el nombre de la operación en el cable; cliente y servidor se despliegan juntos (comparten `Bastion.Contracts`, no hace falta `Name=`).
- dónde vive: rama `transport-words-domain-names`, [PR 116](https://github.com/Arclyne/bastion/pull/116), fusionado en main 4abe7a8 el 2026-12-10. Pruebas como en [[D-324a-la-cola-de-avisos-de-cada|D-324a]]. No se probó en el juego.

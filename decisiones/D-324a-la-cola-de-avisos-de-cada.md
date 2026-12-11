---
tipo: decision
id: D-324a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: estandar
---
# D-324a · La cola de avisos de cada jugador se llama NotificationSubscription
- sobre: [[D-315a-los-nombres-del-codigo-no-dicen|D-315a]], T-108a (grupo 6), D-4 de la auditoría de CoreWCF (cola de avisos)
- Angel decidió (2026-12-10): aplicar el grupo 6 de T-108a (palabras de transporte).
- porqué: «Outbox» solo decía hacia dónde viajan los avisos; la clase es la suscripción de una cuenta: su callback y los avisos que faltan entregarle, en orden. La bitácora ya escribe «subscribed / unsubscribed».
- Claude eligió (sin aprobar), con Fable como asesor: `NotificationOutbox` (Host, Sessions) → `NotificationSubscription`; `_outboxesByAccountId` → `_subscriptionsByAccountId`; `ReplaceOutbox` → `ReplaceSubscription`; locales `currentSubscription` y `replacedSubscription`. El comportamiento no cambia.
- descartado: `PlayerNotificationQueue` (rompe CA1711: un tipo que termina en Queue debe ser colección, y no se apaga la regla); `NotificationQueue` (no dice de quién es); `PlayerNotificationChannel` («Channel» ya es el canal WCF); `PendingNotifications`/`NotificationBacklog` (plural parece colección).
- se quedan: `Enqueue`, `Drain`, `TryDeliver`, `_deliveryScheduler`, `reportFailedDelivery`: «entregar un aviso» es del juego (`PrivateMessageDelivery`, `DeliverVerificationCode`).
- dónde vive: rama `transport-words-domain-names`, [PR 116](https://github.com/Arclyne/bastion/pull/116), fusionado en main 4abe7a8 el 2026-12-10.
- probado (2026-12-10): compila sin avisos nuevos; pasan Domain 655, Application 824, Host 875, Client 1940, Contracts 4, Logging 11, Adapters 28, Persistence 29 e Integration 3. No se probó en el juego.

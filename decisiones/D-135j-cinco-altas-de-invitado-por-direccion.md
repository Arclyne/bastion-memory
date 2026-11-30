---
tipo: decision
id: D-135j
fecha: 2026-11-30
autor: jose
estado: vigente
tema: seguridad
---
# D-135j · Cinco altas de invitado por dirección de red y hora
- Jose decidió (2026-11-30, D-G5 de la propuesta del CU-03):
  - Antes de crear un invitado, el servidor cuenta en `AccessLog` las filas `GUEST_CREATED` de la misma `IpAddress` en la ventana `GuestPolicy.EntryWindow`.
  - Si llegan a `GuestPolicy.MaximumEntriesPerAddress`, rechaza con `GuestEntryRejectedException` y los minutos que faltan para que salga la entrada más vieja (CU-03 RN-07 y FA-03).
  - Valores iniciales: 5 altas en 60 minutos.
- porqué: el dato ya se guarda, sobrevive a los reinicios y da los minutos que pide el FA-03.
- descartado:
  - `PartitionedRateLimiter` con `FixedWindowRateLimiter` (Conroy, 2022), porque solo vive en memoria y un reinicio borra los contadores (Microsoft, 2026, *Rate limiting middleware in ASP.NET Core*);
  - no poner límite.
- Nota: en pruebas locales todos los clientes salen de `127.0.0.1` y comparten el límite.
- dónde vive: PR Arclyne/bastion#51, rama `guest-account`, commit `f412b43`, sin fusionar. `GuestPolicy`, `GuestEntryService` (atiende las entradas de una en una con un `lock` estático para que pedidos simultáneos no pasen el límite) y `AccessLogRepository.ListGuestEntryTimesAfter`.

---
tipo: tarea
id: T-91a
fecha: 2026-12-08
autor: angel
estado: pendiente
grupo: ahora
---
# T-91a · Pasar a Application la lógica de negocio que vive en el Host
- para: José. Orden: tercera. Hallazgos del hilo de Angel sobre qué lógica va en los adaptadores; comprobados en main el 2026-12-08:
  - `Host/Reports/ReportService.cs` (`ReportPlayer`): el Host decide que una sanción de cuenta saca al jugador de juego y luego notifica (CU-27). Moverlo a `PlayerReportService`.
  - La desconexión está repartida entre `NotificationChannelRegistry.UnregisterChannel`, `MatchConnectionWatcher` y `RoomCleanupService`. Juntarla en un caso de uso de Application.
  - 36 `catch (DbUpdateException)`/`catch (DbException)` en 17 archivos del Host (p. ej. `Friends/FriendshipService.cs`): que la persistencia lance una excepción de Application para la falla de almacenamiento (como ya hace `UnitOfWork` en algunos casos) y el Host solo la traduzca.
- Claude eligió (sin aprobar): los nombres y el reparto propuestos; José decide cada uno.
- restricciones (pedido de Angel): basarse solo en documentación oficial (Microsoft Learn de pruebas unitarias, DI y EF Core; xUnit; CoreWCF) y justificar cada decisión con su cita (enlace y sección) en un registro `nuevo.py decision`, también lo que se deje igual.
- hecho cuando: el Host solo traduce y notifica; cada movimiento tiene su decisión y sus pruebas (D-254a).
- bloqueada por: nada (conviene después de T-88a).

---
tipo: decision
id: D-266j
fecha: 2026-12-08
autor: jose
estado: vigente
tema: estandar
reglas: E-83
---
# D-266j · El reporte y el abandono por sanción comparten el ámbito de la llamada
- sobre: [[D-265j-los-services-percall-del-host-reciben|D-265j]], T-88a
- Claude eligió (sin aprobar): `ReportService.ReportPlayer` era el único service que abría dos ámbitos en una llamada: uno para guardar el reporte y otro para sacar de su partida al jugador sancionado. Con los puertos por constructor, `IPlayerReportService` e `IMatchAbandonmentService` salen del mismo ámbito y comparten el `UnitOfWork` y su `DbContext`.
- se queda igual: si el abandono falla, la sanción ya está guardada y solo se registra el error (`MatchClosurePendingException`, `MatchRepositoryException`). Si el reporte falla, la excepción sale antes y el abandono no corre. La partida se lee con `MatchRepository`, que es singleton y crea su propio contexto con `IDbContextFactory`.
- porqué:
  - [DbContext Lifetime, Configuration, and Initialization](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/), «The DbContext lifetime»: «A DbContext instance is designed to be used for a single unit-of-work.» La llamada de reporte es una unidad de trabajo.
  - Por qué `UnitOfWork` recibe un `DbContext` con ámbito aunque el registro es `AddDbContextFactory`: [What's New in EF Core 6.0](https://learn.microsoft.com/en-us/ef/core/what-is-new/ef-core-6.0/whatsnew), «AddDbContextFactory also registers DbContext directly»: lo registra «as a scoped service». Ese registro no cambia con T-88a.
- descartado: dejar un ámbito propio para el abandono, porque volvería a poner `IServiceScopeFactory` en un service `PerCall`, que D-253a prohíbe.
- sin probar en el juego: una sanción de cuenta durante una partida necesita varios reportes; queda cubierta solo por la lectura del código, salvo que José quiera prepararla. El reporte que no llega a sanción sí se probó en el juego el 2026-12-08.
- dónde vive: `src/Bastion.Server.Host/Reports/ReportService.cs`, rama local `host-constructor-ports`, con commit del 2026-12-09; subida el 2026-12-09 en la rama `host-isolated-tests`, con el [PR 88](https://github.com/Arclyne/bastion/pull/88) hacia main.

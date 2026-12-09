---
tipo: tarea
id: T-88a
fecha: 2026-12-08
autor: angel
estado: pendiente
grupo: ahora
---
# T-88a · Quitar IServiceScopeFactory de los services del Host
- para: José. Orden: después de T-89a y antes de T-90a (las pruebas del Host dependen de esto). Decisión: D-253a.
- qué: los 16 services `PerCall` de `src/Bastion.Server.Host` reciben su puerto de Application por constructor, sin `IServiceScopeFactory`, `CreateScope` ni `GetRequiredService`. Ejemplo: `MatchHistoryService` recibe `IPlayedMatchService` y `ListMatchHistoryInRequestScope` desaparece. Revisar aparte los singletons y `BackgroundService` de D-060j y decir si se quedan como están.
- restricciones (pedido de Angel):
  - Cada cambio se basa en documentación oficial: CoreWCF (repositorio CoreWCF/CoreWCF, tag `v1.9.1`, y su documentación), Microsoft Learn de inyección de dependencias en .NET y de la vida del `DbContext` en EF Core. Nada de blogs ni de memoria.
  - Cada decisión se justifica con la cita (enlace y sección) y se anota con `nuevo.py decision`; también lo que se decida dejar igual.
- comprobar: que un service con callbacks o trabajo después de devolver la llamada no use el puerto fuera del ámbito (CoreWCF lo libera al terminar la llamada); que las pruebas existentes pasen; una prueba que demuestre un ámbito por llamada.
- hecho cuando: ningún service `PerCall` usa `IServiceScopeFactory`, D-060j y la excepción de 10.3.1 están corregidas (texto, LaTeX y PDF) y el cambio se probó en el juego.
- bloqueada por: nada.

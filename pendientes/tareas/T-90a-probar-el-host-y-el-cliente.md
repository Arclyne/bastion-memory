---
tipo: tarea
id: T-90a
fecha: 2026-12-08
autor: angel
estado: pendiente
grupo: ahora
---
# T-90a · Probar el Host y el cliente de red aislados
- para: José. Orden: segunda (después de T-89a). Decisión: D-254a.
- qué: `Bastion.Server.Host.Tests` con un fake a mano por puerto de Application; cada prueba revisa solo la traducción (excepción → `FaultException<T>` con su motivo, entrada mal formada, DTO). `Bastion.Client.Networking` contra un servicio falso del contrato. La prueba con `MockDatabase` y aplicación real queda como integración aparte. Más fácil después de T-88a (el Host recibe el puerto por constructor).
- también: marcar D-157j y D-156j como reemplazadas en parte por D-254a.
- restricciones (pedido de Angel): basarse solo en documentación oficial (Microsoft Learn de pruebas unitarias, DI y EF Core; xUnit; CoreWCF) y justificar cada decisión con su cita (enlace y sección) en un registro `nuevo.py decision`, también lo que se deje igual.
- hecho cuando: cada service del Host y cada cliente de red tiene sus pruebas aisladas y pasan.
- bloqueada por: T-89a.

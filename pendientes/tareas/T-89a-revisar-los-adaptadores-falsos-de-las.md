---
tipo: tarea
id: T-89a
fecha: 2026-12-08
autor: angel
estado: pendiente
grupo: ahora
---
# T-89a · Revisar los adaptadores falsos de las pruebas de Application
- para: José. Orden: primera (antes de T-90a, T-88a y T-91a). Decisión: D-254a.
- qué: revisar en `tests/Bastion.Server.Application.Tests` los adaptadores de prueba de entrada y de salida.
  - Entrada: cada prueba entra por el puerto de entrada de Application, sin pasar por el Host ni por atajos internos.
  - Salida: cada `Fake…` de `Fakes/` implementa exactamente la interfaz de su puerto y no tiene lógica de negocio propia.
  - Cada regla de la aplicación tiene su prueba y cada prueba verifica un efecto (D-250a).
- restricciones (pedido de Angel): basarse solo en documentación oficial (Microsoft Learn de pruebas unitarias, DI y EF Core; xUnit; CoreWCF) y justificar cada decisión con su cita (enlace y sección) en un registro `nuevo.py decision`, también lo que se deje igual.
- hecho cuando: cada fake y cada grupo de pruebas está revisado, lo corregido tiene su decisión y la suite pasa.
- bloqueada por: nada.

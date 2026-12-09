---
tipo: decision
id: D-254a
fecha: 2026-12-08
autor: angel
estado: vigente
tema: estandar
reglas: E-89, E-90, E-91
---
# D-254a · Cada capa se prueba aislada con un doble a mano del puerto
- sobre: 12, D-156j, D-157j, D-250a
- Angel decidió (2026-12-08): una prueba que no aísla su capa no la prueba bien. Cada hexágono se prueba solo, con dobles que implementan exactamente la interfaz del puerto:
  - Application: entra por su puerto de entrada (sin Host ni atajos) y sale a `Fake…` de los puertos de salida, sin lógica de negocio propia. Cada regla tiene su prueba y un efecto por prueba (D-250a). Se empieza por aquí (T-89a).
  - Host: la aplicación es un doble a mano del puerto (`IPlayedMatchService`, etc.). Solo se prueba la traducción: excepción → `FaultException<T>` con su motivo, entrada mal formada y DTO.
  - Cliente de red: contra un servicio falso que implementa el contrato.
  - Correr el Host con la aplicación real y el `MockDatabase` es una prueba de integración aparte; no reemplaza las aisladas.
  - Los adaptadores de salida de EF Core solo se prueban contra SQL Server real, y se dejan para después.
- porqué: con la aplicación real detrás, una falla del Host puede venir de cualquier capa y el Host queda sin probar por sí mismo. Corrige la parte de D-157j que hacía de esa prueba la única del Host: el doble que D-156j descartó era lo aislado, aunque basta un fake a mano por puerto en lugar del genérico `FakePortDispatchProxy<TPort>`.
- Claude eligió (sin aprobar): no editar D-157j ni D-156j (son registros de José); José los marca como reemplazados en parte al tomar T-90a.
- dónde vive: T-89a, T-90a.

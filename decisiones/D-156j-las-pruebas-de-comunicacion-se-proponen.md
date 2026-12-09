---
tipo: decision
id: D-156j
fecha: 2026-12-08
autor: jose
estado: reemplazada en parte por D-254a
tema: estandar
---
# D-156j · Las pruebas de comunicación se proponen por lotes
- sobre: 12, E-88, E-89, E-90, E-91, [[D-250a-las-pruebas-siguen-una-tecnica-por|D-250a]]
- Jose decidió (2026-12-08):
  - Las pruebas de la comunicación entre cliente y servidor (contratos, `Bastion.Server.Host` y `Bastion.Client.Networking`) se proponen por lotes. Cada lote junta pruebas con la misma estructura: una prueba modelo explicada paso a paso y las demás con ese molde. Un lote se aprueba antes de empezar el siguiente. Las pruebas de interfaz gráfica quedan fuera por ahora.
  - Un proyecto de pruebas por hexágono: `Bastion.Contracts.Tests` (nuevo), `Bastion.Server.Host.Tests` (nuevo, desde el lote 3) y el `Bastion.Client.Tests` que ya existe. Ninguno mezcla cliente y servidor.
  - Lote 1 aprobado: `TestContractAssembly`, cuatro pruebas por reflexión sobre todos los contratos (`[DataMember]`, `[EnumMember]`, ida y vuelta por el serializador y `[KnownType]` de cada notificación).
- reemplazado en parte: José había elegido un doble genérico, `FakePortDispatchProxy<TPort>`, en un proyecto `tests/Bastion.TestDoubles`, para reemplazar la aplicación al probar el Host. Quedó descartado por [[D-157j-las-pruebas-entran-por-el-contrato|D-157j]]: ahora la aplicación es la real y solo cambian los adaptadores.
- porqué: el diagnóstico de pruebas del 2026-12-08 encontró que `Bastion.Server.Host` y los contratos no tienen pruebas y que en `Bastion.Client.Networking` solo se detecta el 30 % de los mutantes. La arquitectura hexagonal permite probar cada proyecto por separado.
- descartado:
  - un proyecto transversal `Bastion.Communication.Tests` (mezclaba los dos lados);
  - que cada clase de prueba implemente las interfaces que necesita, repartida en clases parciales (unos 140 miembros escritos a mano);
  - NSubstitute (paquete nuevo que pide el visto bueno del equipo).
- Claude eligió (sin aprobar), plan anterior, reemplazado por el de [[T-69j-adaptar-la-propuesta-de-pruebas-por|T-69j]]: 1 contratos; 2 motivos de rechazo en el cliente (34 casos): una prueba por enumeración que llama directo al traductor y compara los nombres de todos los valores con el ayudante `EnumTranslation`; 3 fallas del servidor con el doble genérico en lugar de la aplicación; 4 guardas y operaciones de un solo sentido; 5 flujos normales del servidor; 6 motivos del servidor y registro de canales; 7 a 10 como el plan nuevo. Unos 426 casos.
- dónde vive: el lote 1 está en la rama local `communication-tests` del repositorio (commit «Add contract convention tests», sin subir). Las dos propuestas completas están en el vault: la anterior en [[propuesta-pruebas-doble-generico]] y la nueva en [[propuesta-pruebas-adaptadores]]. Las copias para trabajar siguen en `bastion2.0/context/revision-pruebas/propuesta-pruebas/`.

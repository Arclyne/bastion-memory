---
tipo: tarea
id: T-95j
fecha: 2026-12-09
autor: jose
estado: pendiente
grupo: construir
---
# T-95j · Juntar el manejo de fallas repetido para reducir pruebas
- sobre: el plan [[T-94j-rehacer-el-plan-de-pruebas-de|T-94j]] y su criterio [[D-275j-cada-lote-de-pruebas-decide-que|D-275j]]; propuesta completa en [[propuesta-abstracciones]] (copia de trabajo en `bastion2.0/context/revision-pruebas/`).
- qué se repite: la conversión de fallas. Los 16 clientes de red capturan las mismas dos fallas de conexión; los 16 servicios de WCF tienen cada uno su escalera de `catch` (sesión, base de datos, repositorios); 34 modelos de vista capturan las mismas tres fallas del servidor en 50 bloques (38 reaccionan igual a las tres; 67 de 190 cláusulas sin cubrir).
- Claude eligió (sin aprobar), tres partes que se aprueban por separado:
  - A. clientes de red: el canal recibe la traducción y hace el `try` una vez (Microsoft Learn, «Best practices for exceptions», sección «Use exception builder methods»);
  - B. Host: un `IErrorHandler` de CoreWCF (viene en la 1.9.1) para base de datos y repositorios, y una frontera común para el token y la sesión inválida (Microsoft Learn, «IErrorHandler Interface» y «Error handling» de WCF);
  - C. modelos de vista: un ejecutor inyectado que hace el pedido, escribe la bitácora y devuelve qué pasó; el modelo de vista decide qué mostrar (las vistas de Gum no se tocan).
- regla para las pruebas: una prueba por método y resultado cuenta solo lo que decide el método; lo que decide la pieza común se prueba ahí, más una prueba por clase de que la usa.
- estimado: unos 230 casos menos que el plan (entre 180 y 260), de unos 3,620 a unos 3,390 y de unos 2,800 a unos 2,580 métodos; la cobertura no baja.
- orden: C antes de los lotes 13 y 14; A y B antes del lote 15 (tocan código de los lotes 1 a 8).
- decide José: aprobar cada parte. B espera hablar con Angel por su tarea sobre la lógica del Host.
- hecho cuando: cada parte aprobada está aplicada, probada en el juego y con sus pruebas reducidas, o descartada en una decisión.
- bloqueada por: la aprobación de José.

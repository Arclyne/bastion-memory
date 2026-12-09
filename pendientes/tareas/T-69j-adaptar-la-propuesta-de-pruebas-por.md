---
tipo: tarea
id: T-69j
fecha: 2026-12-08
autor: jose
estado: pendiente
grupo: construir
---
# T-69j · Adaptar la propuesta de pruebas por lotes a adaptadores de prueba
- porqué: José pidió (2026-12-08) que las pruebas sigan el camino del hexágono con adaptadores de prueba que usen las mismas interfaces que los reales ([[D-157j-las-pruebas-entran-por-el-contrato|D-157j]]). El plan de [[D-156j-las-pruebas-de-comunicacion-se-proponen|D-156j]] se rehízo desde el lote 2.
- estado (2026-12-08): propuesta entregada, completa en [[propuesta-pruebas-adaptadores]]; la anterior en [[propuesta-pruebas-doble-generico]]. Dos pruebas modelo probadas en una copia:
  - lote 3, servidor: `MockDatabase`, repositorios en memoria y `TestMatchHistoryService` (4 pruebas);
  - lote 2, cliente: `TestMatchHistoryClient` con una fila por cada valor del motivo de rechazo.
- plan, sin aprobar (Claude eligió):
  1. contratos (hecho);
  2. motivos por el cliente real;
  3. adaptadores de prueba del servidor;
  4. fallas del servidor;
  5. flujos normales del servidor;
  6. notificaciones del servidor;
  7. fallas del cliente;
  8. flujos de los clientes sin pruebas;
  9. notificaciones del cliente;
  10. valores límite y limpieza.
- choca con: la rama `tests-by-technique` de Angel ([[D-250a-las-pruebas-siguen-una-tecnica-por|D-250a]], sin subir) cambia 60 archivos de `tests/`, quizá algunos de los mismos.
- hecho cuando: José aprueba (o corrige) las pruebas modelo de los lotes 2 y 3 y las escribe en la rama `communication-tests`.
- bloqueada por: nada.

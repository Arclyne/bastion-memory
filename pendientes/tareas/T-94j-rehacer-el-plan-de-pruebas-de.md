---
tipo: tarea
id: T-94j
fecha: 2026-12-09
autor: jose
estado: pendiente
grupo: construir
---
# T-94j · Rehacer el plan de pruebas de dominio, aplicación y cliente
- porqué: José pidió (2026-12-09) rehacer el plan original de pruebas (el diagnóstico del 2026-12-08 con sus 21 cambios), mantener los lotes 1 a 8 de T-69j y usar la misma idea para bajar el número de pruebas, subir la cobertura y quitar las que revisan la misma lógica.
- documento: [[plan-pruebas-rehecho]] (copia de trabajo en `bastion2.0/context/revision-pruebas/`, fuera del repositorio), sobre el [[diagnostico-pruebas]], con las mediciones del 2026-12-09 sobre la rama `host-isolated-tests`.
- Claude eligió (sin aprobar), lotes 9 a 17:
  9. juntar la rama `review-application-fakes` ([[D-261j-los-cambios-de-t-89a-se|D-261j]]) y decidir qué pasa con el parche de [[D-250a-las-pruebas-siguen-una-tecnica-por|D-250a]] (T-92j);
  10. dominio: cubrir `MatchSearch`, `Report` y los bordes del tablero; teorías por partición; una prueba por efecto; constantes y razones de `InvalidOperationException`;
  11. aplicación: quitar lo que repite reglas del dominio, una prueba por efecto, teorías de rechazos, constantes;
  12. cliente: de las 99 pruebas que llaman directo a los traductores, quitar las que ya detecta su cliente de red; la clase base del chat una sola vez; dos pares idénticos;
  13. cliente: modelos de vista de amigos y chat, `SearchChoiceStore`, `LanguagePreferenceStore` y `JoinedMatchViewModelSet` (`Navigator` aparte, cambia código de producción);
  14. cliente: una prueba por efecto, teorías, MC/DC en guardas como la de `ReportDialogViewModel.Send`, el caso contrario de las 61 verificaciones solo negativas, `Task.Delay` y constantes;
  15. Host y clientes de red con el mismo criterio (toca las pruebas de los lotes 1 a 8; pide permiso);
  16. consultas contra SQL Server (T-93j; pide permiso);
  17. un flujo de GitHub que corra las pruebas en cada PR (pide permiso).
- criterio: la combinación de técnicas de [[D-275j-cada-lote-de-pruebas-decide-que|D-275j]] (José la aprobó el 2026-12-09).
- vistas de Gum: sin pruebas unitarias, se prueban abriendo el juego ([[D-277j-las-vistas-de-gum-no-llevan|D-277j]]).
- estimado: se juntan o se quitan unas 650 pruebas y se agregan unas 270; quedan unos 3,620 casos (entre 3,500 y 3,770; hoy 3,974) y unos 2,800 métodos (hoy 3,517); la cobertura no baja en ningún proyecto y sube en ramas (dominio a unos 96 %, aplicación 97 %, Host 96 %) y en modelos de vista (a unos 83 % de líneas). Sin el lote 13 serían unos 3,490 casos; sin el 15, unos 260 más.
- decide José: esperar el parche de Angel o rehacer sus reglas (Claude recomienda rehacerlas); por dónde empezar (Claude recomienda 9 y 10). Si aprueba quitar pruebas que repiten otra capa, preguntarle a Angel: D-250a lo descartó cuando el Host y la red no tenían pruebas. Falta decidir el lote 15 y avisarle a Angel que las técnicas se citan de libros y artículos, no de documentación oficial.
- hecho cuando: José aprueba el plan y los lotes que elija están escritos, con commit aprobado.
- bloqueada por: la aprobación de José. 

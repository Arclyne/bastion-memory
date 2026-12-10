---
tipo: decision
id: D-290j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: reglas
---
# D-290j · El SAD cuenta la regla de la desconexión en su versión 0.12
- sobre: [[T-96j-decidir-la-partida-cuando-un-jugador|T-96j]], [[D-289j-la-desconexion-sin-regreso-reemplaza-en|D-289j]], [[D-278j-solo-la-conexion-perdida-se-libra|D-278j]], [[D-281j-la-regla-de-la-desconexion-vive|D-281j]], [[D-287j-el-servidor-decide-la-conexion-perdida|D-287j]], [[CU-17-abandonar-partida|CU-17]] y [[CU-19-reconectar-partida|CU-19]].
- Jose decidió (2026-12-09, «corrigue el documento SAD par aque se alinie y se vea el cambio»): el SAD se corrige él mismo, sin esperar a Angel, y el cambio debe verse en el documento. Su origen queda escrito: la petición de diseñar una regla que se ajuste a cualquier contexto en el momento de la desconexión y que se aplique de forma uniforme.
- José pidió (2026-12-09, «ya abri yo el arquitect, utiliza ese para abrir el proyecto para modificar los diagramas»): V-08 se redibuja en el Enterprise Architect que él abrió, no en TikZ.
- porqué: los requisitos, el SAD y el vault deben contar la misma regla que el código (D-289j); la regla nueva cambia una salida que el SAD describía como abandono.
- Claude eligió (sin aprobar):
  - versión SAD v0.12 con decisión complementaria nueva `SAD ADR-016` (cuatro alternativas: dejar el abandono, botón «Reclamar victoria», pausar la partida, una sola regla del dominio) y riesgo nuevo `SAD R-25` (cortar la red a propósito no pierde elo).
  - evidencia nueva `SAD EV-07` con las pruebas en vivo de los lotes 7 y de la tarjeta, sin números de mutantes.
  - `SAD V-08` en dos partes horizontales, pasos 1 a 29 y 30 a 48, dentro del modelo `diagramas/ea/vistas-ejecucion-v08-v11.qea` (antes `…-v09-v11.qea`); la imagen vieja de una sola página se quitó del repositorio.
  - la transición a construcción cambia la fila de CU-17 RN-06 por tres filas (CU-17 y CU-19, CU-18, CU-25 y CU-26) con lo que falta corregir en los requisitos.
  - una fila nueva en «Uso de IA generativa» para el diseño de la regla y el redibujo de V-08.
- descartado: dibujar V-08 en TikZ, que era el plan de Claude mientras EA no abría, porque José abrió EA. Claude tampoco cambió la fecha del sistema para que abriera la versión de prueba.
- dónde vive: rama `sad-desconexion` del repositorio `Arclyne/bastion_game_sad`, en el worktree `Diseño/proyecto/bastion_game_sad-desconexion`; José pidió subirla («Sí, súbela con PR»): PR Arclyne/bastion_game_sad#8, abierto el 2026-12-09, sin conflictos y sin unir. José pidió (2026-12-09, «regenera la versión en Word del SAD para tener la version mas actual, generalo como un nuevo documento»): `Equipo4_SAD-Bastion-v0.12.docx`, 117 páginas, junto al `Equipo4_SAD-Bastion.docx` de la v0.11, que no se tocó; José pidió agregarlo al PR («Sí, agrégalo al PR»), y ya está en el PR #8. Se hizo con el mismo proceso de la v0.11 (tex4ht a HTML y Word). `diseno/arquitectura.md` sigue verificada contra la v0.2 y no se tocó.

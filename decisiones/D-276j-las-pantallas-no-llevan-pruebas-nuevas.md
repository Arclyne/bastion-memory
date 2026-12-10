---
tipo: decision
id: D-276j
fecha: 2026-12-09
autor: jose
estado: reemplazada por D-277j
tema: estandar
---
# D-276j · Las pantallas no llevan pruebas nuevas
- sobre: el plan [[T-94j-rehacer-el-plan-de-pruebas-de|T-94j]], su criterio [[D-275j-cada-lote-de-pruebas-decide-que|D-275j]] y la propuesta [[T-95j-juntar-el-manejo-de-fallas-repetido|T-95j]].
- José decidió (2026-12-09, «no es necesario realizar pruebas de pantallas»): las pantallas no llevan pruebas nuevas.
- Claude lo leyó como los modelos de vista del cliente (`…ViewModel`, con 864 pruebas), no como las vistas de Gum (`…View`, sin pruebas). José no lo ha confirmado; si eran las vistas, esta decisión no cambia el plan y los lotes 13 y 14 regresan.
- porqué: lo decidió José; la materia pide pruebas unitarias sin decir de qué capa, y el dominio, la aplicación, el Host y la red ya llevan las suyas.
- Claude eligió (sin aprobar):
  - las 864 pruebas de pantallas que ya existen (814 métodos) se quedan como están: ni se agregan, ni se rehacen, ni se quitan;
  - se descartan los lotes 13 y 14, las 8 pruebas del chat del lote 12 y la parte C de T-95j (el ejecutor de pedidos);
  - la cobertura de los modelos de vista (74.2 %) deja de ser meta;
  - `LanguagePreferenceStore` vive en `Localization`, no es pantalla: pasa al lote 12 (unas 4 pruebas).
- efecto: el plan pasa de unos 3,620 a unos 3,580 casos; los métodos se quedan en unos 2,800. Con T-95j (solo red y Host), unos 3,450 casos y 2,680 métodos.
- se deja igual: las pruebas de red, traductores, idioma y plataforma del proyecto de pruebas del cliente; la parte de Angel en [[D-250a-las-pruebas-siguen-una-tecnica-por|D-250a]] que ya está en las pruebas de pantallas.
- queda sin hacer: pruebas de amigos, chat, `SearchChoiceStore`, `JoinedMatchViewModelSet` y `Navigator`; la guarda de `ReportDialogViewModel.Send`; el caso contrario de 61 pruebas negativas; la espera con `Task.Delay` de `TestMainMenuViewModel`.
- pendiente: que José confirme la lectura de «pantallas»; y, si eran los modelos de vista, si las 864 pruebas existentes también se quitan.
- dónde vive: [[plan-pruebas-rehecho]] (secciones 1, 4 y 6) y [[propuesta-abstracciones]].

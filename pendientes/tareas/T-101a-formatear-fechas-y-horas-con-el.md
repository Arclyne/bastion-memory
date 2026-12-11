---
tipo: tarea
id: T-101a
fecha: 2026-12-10
autor: angel
estado: pendiente
grupo: ahora
---
# T-101a · Formatear fechas y horas con el idioma elegido
- qué: B-2. Las fechas y horas salen con la cultura equivocada según el cliente: «10 Dec 2026» en un cliente es-MX y «10 dic 2026» en otro. Además, el espacio U+202F que va antes de a. m./p. m. se ve como «?» porque Nunito no lo tiene, y el silencio dice «p.m..» porque `ChatMutedUntilFormat` agrega otro punto. Sospecha sin comprobar: la cultura se pone dentro de un flujo async y se pierde tras el await.
- arreglo propuesto (sin aprobar): formatear con la cultura de `LanguageService.CurrentLanguage`, usar un formato de hora fijo y quitar el punto final.
- de dónde: Informe: carpeta del proyecto `prueba-completa-2026-12-10/informe.md` (prueba en la nube de main 85211ed, 2026-12-10).
- hecho cuando: historial, chat y avisos salen en el idioma elegido en todos los clientes, sin «?».
- bloqueada por: nada.

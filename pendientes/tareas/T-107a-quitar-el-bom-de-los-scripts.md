---
tipo: tarea
id: T-107a
fecha: 2026-12-10
autor: angel
estado: pendiente
grupo: ahora
---
# T-107a · Quitar el BOM de los scripts SQL o cambiar la plantilla
- qué: B-9. Los 21 .sql traen BOM. Con la plantilla de D-141a (stdin), el sqlcmd de mssql-tools18 en la imagen 2022-latest responde Msg 102 en la línea 1, y aun así `docker exec` devuelve 0. Con `-i` dentro del contenedor los 21 corren limpios desde cero.
- arreglo propuesto (sin aprobar): guardar los .sql sin BOM, o cambiar la plantilla a `docker cp` y `-i`. Falta comprobarlo en el Mac.
- de dónde: Informe: carpeta del proyecto `prueba-completa-2026-12-10/informe.md` (prueba en la nube de main 85211ed, 2026-12-10).
- hecho cuando: la plantilla corre los 21 scripts sin error y falla con código distinto de 0 cuando algo sale mal.
- bloqueada por: nada.

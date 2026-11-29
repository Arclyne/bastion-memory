---
tipo: tarea
id: T-37a
fecha: 2026-11-29
autor: angel
estado: pendiente
grupo: construir
---
# T-37a · Agregar el icono y los enlaces a redes a la base de datos
- porqué: CU-07 y CU-08 usan `id_icono` del Usuario y la entidad `EnlaceRed`, pero la tabla `Account` no tiene columna de icono y no hay tabla de enlaces (`codigo/mapa-codigo.md`, 2026-11-29).
- hecho cuando: un script nuevo en `database/` agrega el icono (toda cuenta nace con el primero, CU-07 RN-06) y la tabla de enlaces (a lo sumo 4 por cuenta, RN-02), y EF Core los mapea.
- bloqueada por: nada; va antes de construir CU-07.

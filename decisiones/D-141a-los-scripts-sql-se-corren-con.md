---
tipo: decision
id: D-141a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: proyecto
---
# D-141a · Los scripts SQL se corren con docker exec en bastion-sql sin escribir la contraseña
- Angel decidió (2026-11-30): cada vez que tenga que correr un script de `database/`, Claude le da este comando listo para copiar, desde la carpeta del repositorio en la Mac (cambiando el script):
  ```
  docker exec -i bastion-sql bash -c '
    SQLCMD=$(ls /opt/mssql-tools18/bin/sqlcmd /opt/mssql-tools/bin/sqlcmd 2>/dev/null | head -1)
    "$SQLCMD" -S localhost -U sa -P "${MSSQL_SA_PASSWORD:-$SA_PASSWORD}" -C -I -b
  ' < database/NN_nombre.sql
  ```
  - La base corre en Docker, en el contenedor `bastion-sql`. Los scripts que crean o alteran tablas se corren con `sa`: `BastionServerConnection` no puede cambiar tablas.
  - La contraseña de `sa` nunca se escribe, se muestra ni se copia: las comillas simples hacen que la variable se expanda dentro del contenedor.
  - `-C` acepta el certificado propio del servidor, `-I` activa QUOTED_IDENTIFIER y `-b` hace fallar el comando si el script falla. El script entra por la entrada estándar.
  - Excepción: `01_create_database.sql` pide `-v BastionServerPassword="..."`, que escribe la persona; no se inventa ni se guarda en archivos.
  - Después de correrlo se comprueba que se aplicó (la tabla o columna nueva, o las consultas de prueba del script), sin mostrar contraseñas ni cadenas de conexión.
- porqué: no escribir la contraseña en la terminal ni en el historial. Claude le dio antes un comando con `sqlcmd` suelto y variables `SQLCMD*` que falló (`Login failed for user ''`).
- Claude eligió (sin aprobar): para varios scripts, un `for` sobre los nombres con `|| break`.
- descartado: `sqlcmd` instalado en la Mac con variables `SQLCMDSERVER`, `SQLCMDUSER` y `SQLCMDPASSWORD`.
- dónde vive: sin código; es la forma de trabajo de Angel. José no lo ha visto.

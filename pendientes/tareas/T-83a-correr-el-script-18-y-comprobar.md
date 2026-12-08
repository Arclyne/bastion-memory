---
tipo: tarea
id: T-83a
fecha: 2026-12-03
autor: angel
estado: pendiente
grupo: probar
---
# T-83a · Correr el script 18 y comprobar que el servidor lee las sesiones
- hecho cuando: `database/18_remove_unused_close_reasons.sql` corrió con el comando de D-141a, los dos CHECK ya no aceptan `REMOTE_LOGOUT`, `ACCOUNT_DELETED` ni `PASSWORD_RESET`, y un servidor de la rama `qodana-full-moderate` inicia sesión y cambia la contraseña (recorre todos los propósitos) sin fallar al leer filas (D-207a), y el servidor arranca leyendo `Mail` y `ProfilePhotos` de `appsettings` con sus propiedades `init` (D-214a).
- bloqueada por: que la rama `qodana-full-moderate` se fusione o se pruebe desde ella.

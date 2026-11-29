---
tipo: tarea
id: T-22a
fecha: 2026-11-23
autor: angel
estado: pendiente
grupo: proyecto
---
# T-22a · Conectarse al host por nombre de dominio en vez de IP
- hecho cuando: un cliente en otra computadora se conecta al servidor (host) escribiendo un nombre de dominio fijo, sin tener que buscar la IP de la computadora que hace de servidor cada vez; se probó entre dos computadoras.
- pidió: Angel, 2026-11-23.
- lo que hay hoy (leído en el código, sin probar): el cliente arma la dirección en `ServerAddress.Create` con el host de la variable de entorno `ServerAddress.HostVariable`; si no está, usa `EndpointCatalog.DefaultHost` (la misma computadora). El host ya acepta un nombre además de una IP; lo que falta es que el servidor tenga un nombre que la red resuelva. El servidor escucha con `UseNetTcp` en `Program.cs`.
- Angel decidió (2026-11-23): el nombre sale del archivo `hosts` de cada computadora cliente (el que empieza con "This is a sample HOSTS file used by Microsoft TCP/IP for Windows"; en Windows `C:\Windows\System32\drivers\etc\hosts`, en macOS `/etc/hosts`). Se agrega una línea `<IP del servidor> <nombre>` y el cliente usa ese nombre en `ServerAddress.HostVariable`.
- falta: elegir el nombre, documentar el paso para el equipo, y saber que si la IP del servidor cambia (red con DHCP) hay que corregir la línea en cada cliente. Editar `hosts` pide permisos de administrador. Ver si el certificado del servidor (`ServerAddress.ThumbprintVariable`) sigue validándose por huella y no por nombre.
- bloqueada por: nada.

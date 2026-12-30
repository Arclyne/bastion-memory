---
tipo: tarea
id: T-274j
fecha: 2026-12-30
autor: jose
estado: pendiente
grupo: ahora
---
# T-274j · Unir en orden los cuatro PR de cuentas y correr sus scripts
- porqué: los PR salen uno del otro. Primero Arclyne/bastion#121 (inicio de sesión, lotes 1 a 6, con el código por correo del #120), luego #122 (lotes 7 a 12), #123 (crear cuenta) y #124 (invitado). Antes de unir cada uno hay que revisar que apunte a main.
- antes de abrir el servidor nuevo, cada quien corre en su base los scripts 22, 23, 24 y 25, y actualiza juntos el servidor y el juego. En la base de José ya están.
- revisiones automáticas: Qodana falla porque rechaza la licencia del proyecto (alguien del equipo la renueva); SonarCloud no aprobó el #122 por contraseñas y direcciones inventadas que solo están en las pruebas.
- hecho cuando: los cuatro están en main, el #120 está cerrado, y el mapa del código y las fichas de CU-01 a CU-03 se actualizaron desde main.
- bloqueada por: la revisión del equipo.

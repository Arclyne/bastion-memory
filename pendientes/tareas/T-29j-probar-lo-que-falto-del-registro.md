---
tipo: tarea
id: T-29j
fecha: 2026-11-28
autor: jose
estado: pendiente
grupo: probar
---
# T-29j · Probar lo que faltó del registro
- hecho cuando, en la rama del PR Arclyne/bastion#44 o en main ya fusionado y en pantalla:
  - un correo de verdad llegó por SMTP (solo se probó el modo carpeta);
  - se vieron el diálogo de menor de edad, el de correo en uso, las sugerencias de apodo ocupado y los términos desactualizados (CU-02 FA-11);
  - se vio el servidor caído con «Reintentar» y la conexión perdida;
  - se vieron un código vencido y el tercer código equivocado.
- bloqueada por: nada. Las pruebas automáticas cubren estos casos. La prueba en vivo del 2026-11-28 cubrió el resto (bitácora de ese día).
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#123, fusionado el 2027-01-02: se vieron en el juego el correo en uso y las sugerencias de apodo. Falta: un correo real por SMTP, un menor de edad, el servidor caído con «Reintentar», el código vencido y el tercer código equivocado.

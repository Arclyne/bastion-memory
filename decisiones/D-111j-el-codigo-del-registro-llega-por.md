---
tipo: decision
id: D-111j
fecha: 2026-11-28
autor: jose
estado: vigente
tema: seguridad
---
# D-111j · El código del registro llega por correo con MailKit
- Jose decidió (2026-11-27, opciones A1 y C1 de la propuesta del registro):
  - El servidor manda el código con MailKit por SMTP. En Development también puede escribir archivos `.eml` en una carpeta; fuera de Development el servidor no arranca con ese modo.
  - Un solo intento de envío. Si falla, la cuenta queda creada, el cliente dice que el correo no salió y el jugador pide otro desde la verificación.
  - El correo sale en el idioma de la cuenta.
- porqué: CU-02 manda el código por correo, y el proyecto no tenía servicio de correo (el segundo factor lo evitó con la app, D-098j).
- Claude eligió (sin aprobar), y José aprobó el código por lotes: la sección `Mail` de la configuración, con los datos de SMTP revisados al arrancar.
- abierto: cada computadora necesita esa sección. En Development va en `appsettings.Development.json`, que el repositorio ignora (ficha de CU-02).
- dónde vive: PR Arclyne/bastion#44 (`Bastion.Server.Adapters.Mail`, `Program`).

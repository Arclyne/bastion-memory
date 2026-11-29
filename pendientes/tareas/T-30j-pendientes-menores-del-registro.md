---
tipo: tarea
id: T-30j
fecha: 2026-11-28
autor: jose
estado: pendiente
grupo: construir
---
# T-30j · Pendientes menores del registro
- hecho cuando:
  - el inicio de sesión, el cuestionario y la verificación comparten un aviso (`NoticeViewModel`) y un diálogo de falla, en vez de tres copias (propuesta P-24 del lote 6);
  - la falla de cuenta pendiente del inicio de sesión trae el correo enmascarado y si el último envío falló (CU-01 FA-08; propuesta P-17 A; D-110j);
  - `LanguagePicker` se desuscribe de `ILanguageService.LanguageChanged`. Hoy cada pantalla de inicio de sesión o de registro que se descarta queda viva (ya pasaba en main);
  - la falla del servidor del registro muestra el identificador de incidencia (CU-02 EX-04); hoy `ServerErrorException` no lo trae;
  - en la revisión, un correo largo no se corta a media palabra, y el botón de aceptar las reglas se nota más cuando está marcado.
- bloqueada por: nada.

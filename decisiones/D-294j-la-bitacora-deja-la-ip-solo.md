---
tipo: decision
id: D-294j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: construir
---
# D-294j · La bitácora deja la IP solo en los avisos de seguridad
- sobre: [[T-97j-quitar-de-la-bitacora-la-estructura|T-97j]] (lote 5, pregunta 3 del documento).
- Jose decidió (2026-12-09): a «¿Qué hago con la IP en el lote 5?» respondió «Como recomiendas».
  - se quita la IP de los 11 errores del Host (inicio de sesión 7, registro 4); con eso, los métodos privados que traducen las fallas ya no reciben la IP.
  - se deja en los avisos de seguridad: cliente modificado al reportar, al cambiar el perfil y la foto; invitado que reporta; límite de invitados por dirección. La carpeta de la bitácora debe quedar protegida en la máquina virtual.
- porqué: en un error de base de datos la IP no ayuda a encontrar la falla; en un aviso de seguridad es el único rastro de quién lo intentó. La guía de bitácoras de OWASP pide no guardar datos personales que el propósito del registro no necesite.
- Claude eligió (sin aprobar): el aviso del registro «The client sent data the server rejects» (`AccountRegistrationService`), que el inventario del documento no contaba, también conserva la IP, porque es otro aviso de cliente modificado.
- descartado: quitarla de todo (se pierde el rastro de los intentos sospechosos); seudonimizarla con una llave nueva (un secreto más); mover el rechazo por límite a la bitácora de accesos (cambia el esquema que comparte Angel).
- dónde vive: rama local `safe-logging` en `bastion2.0/wt-bitacora` (lote 5), en el PR #90 de Arclyne/bastion; documento `context/revision-bitacora/propuesta-bitacora.md`, sección 7.

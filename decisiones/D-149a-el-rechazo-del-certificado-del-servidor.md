---
tipo: decision
id: D-149a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: reglas
---
# D-149a · El rechazo del certificado del servidor se muestra como conexión perdida y se registra en el log
- Angel decidió (2026-11-30): cuando el cliente rechaza el certificado del servidor (falta `BASTION_SERVER_THUMBPRINT` o no coincide), el jugador sigue viendo «Se perdió la conexión»; solo el log del cliente dice que fue un rechazo de certificado. Sin pantallas nuevas.
- Angel decidió (2026-11-30): el cuadro de descripción del reporte (CU-27) muestra «Cuéntanos qué pasó (opcional)»; antes mostraba el texto por defecto de Gum «Text Placeholder(loc)».
- porqué: el jugador no puede arreglar un certificado mal configurado y en los dos casos haría lo mismo (intentar más tarde); en la prueba en vivo del 2026-11-30 tardó en encontrarse la causa porque el log no la decía.
- Claude eligió (sin aprobar): el registro va en `ThumbprintX509CertificateValidator.Validate` con nivel Error, la huella recibida y `ExpectedThumbprintConfigured` (distingue variable ausente de huella distinta); el texto en inglés es «Tell us what happened (optional)», clave `ReportDescriptionPlaceholder`. Fable 5.2 lo revisó como asesor.
- descartado: un mensaje distinto para el jugador (no le sirve y puede asustarlo); registrar en `ServiceFailureTranslator` (es puro y `SecurityNegotiationException` también cubre fallas del saludo TLS que no son de certificado).
- dónde vive: PR Arclyne/bastion#55 (rama `report-hint-cert-log`), fusionado en main b76370a el 2026-11-30. El texto «Cuéntanos qué pasó (opcional)» se vio en el juego ese día. Compila sin warnings del compilador y pasan las 2,202 pruebas (2026-11-30, en la Mac de Angel). Sin probar en el juego.

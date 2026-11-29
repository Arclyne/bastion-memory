---
tipo: decision
id: D-109j
fecha: 2026-11-28
autor: jose
estado: vigente
tema: interfaz
---
# D-109j · El registro es un cuestionario de una pregunta por paso
- Jose decidió (2026-11-28, al aprobar las propuestas del lote 6 del registro en el journal):
  - «Crear cuenta» del inicio de sesión abre un cuestionario con una pregunta por paso: idioma, fecha de nacimiento, apodo, correo, contraseña y reglas del juego. Al final, una revisión con «Cambiar» en cada respuesta.
  - Día, mes y año son campos que solo guardan dígitos, y el modelo de vista los convierte al validar (journal R-144).
  - Escape cierra primero el diálogo abierto; sin diálogo, pregunta antes de salir del registro (journal R-146).
  - Las fallas de red o del servidor salen en un diálogo, con «Reintentar» solo cuando el servidor no respondió (journal R-145).
  - Si los términos cambiaron mientras se llenaba (CU-02 FA-11), «Crear cuenta» se desactiva.
  - Un menor de AgePolicy.MinimumAge años ve un diálogo y vuelve al inicio de sesión. Si llega desde la revisión, se borran el apodo y el correo (CU-02 RN-13).
- porqué (R-144): ligar el `TextBox` a un `int` con un convertidor de Gum reescribe el texto en cada tecla: «05» queda en «5» y una letra vacía el campo.
- Claude eligió (sin aprobar), y José aprobó el código por lotes: la tarjeta arriba de la pantalla, las reglas de la contraseña en gris que pasan a verde (`PasswordRuleMet`) y el diálogo de dos opciones `ChoiceDialogView`.
- dónde vive: PR Arclyne/bastion#44, rama `feature/registration`, sin fusionar (`RegistrationView`, `RegistrationViewModel`).

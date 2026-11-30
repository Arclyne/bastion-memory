---
tipo: decision
id: D-121a
fecha: 2026-11-29
autor: angel
estado: vigente
tema: interfaz
---
# D-121a · La sección Cuenta de Ajustes cambia la contraseña y cierra sesión
- Angel decidió (2026-11-29): construir la sección Cuenta de Ajustes con el cambio de contraseña completo (CU-04) y el cierre de sesión (CU-01 RN-17), que no existía. Angel lo probó en vivo y funciona.
- porqué: D-119a deja Cuenta como lo primero que se construye de Ajustes.
- Claude eligió (sin aprobar):
  - un endpoint nuevo `accountsettings` con `IAccountSettingsService` (`ChangePassword`, `LogOut`), separado de `IAccountService`;
  - al cambiar la contraseña se cierran las demás sesiones abiertas de la cuenta (`SessionCloseReason.CredentialsChanged`) y la operación devuelve cuántas cerró;
  - la contraseña actual equivocada cuenta como intento fallido; si bloquea la cuenta, se cierran todas sus sesiones;
  - si falta el formulario, el rechazo es `PolicyNotMet`;
  - la regla «sin tu correo» solo la revisa el servidor, porque el cliente no conoce el correo;
  - si la validación local falla, los campos no se vacían (el canvas lo propone; CU-04 FA-02 dice vaciarlos);
  - cerrar sesión regresa al inicio de sesión aunque el servidor no responda;
  - el aviso por correo del cambio (CU-04 RN-05) queda para después, junto con el del segundo factor (T-26j).
- dónde vive: PR Arclyne/bastion#47, rama `account-settings`, commit 8ede05f, fusionado en main 528bd3f (2026-11-30) (`SettingsViewModel`, `PasswordChangeViewModel`, `SettingsPanel`, `PasswordChangeService`, `LogoutService`). Las 1,669 pruebas pasan (2026-11-29).

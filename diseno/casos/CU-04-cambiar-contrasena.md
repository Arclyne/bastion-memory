---
tipo: caso
id: CU-04
nombre: Cambiar la contraseña
prioridad: Must
categoria: Obligatorio
estado: con código
decisiones: REQ D-28, D-118a, D-119a, D-121a, D-358j, D-359j, D-360j
verificado: 2026-11-29 (Angel: PR Arclyne/bastion#47, 1,669 pruebas en verde y probado en vivo por Angel; Claude no vio la prueba en vivo); 2026-11-30 (Claude de Angel: en main por el PR #47, merge 528bd3f; main cfc35ae compila y pasa las pruebas); 2026-12-31 (Claude de José: rama del PR Arclyne/bastion#125, compilada, con sus pruebas y probada en el juego; main sigue sin esos cambios)
---
# CU-04 · Cambiar la contraseña
Fuente: `requisitos-bastion/casos/CU-04-cambiar-contrasena.tex` (no se copia).

Prototipo: canvas de alta fidelidad, página «06 · Ajustes», tarjetas a02 (fila Contraseña), a06 (diálogo), a10 (flujo) y a16 (diálogo con error) (D-118a, D-119a).

## Código
- `IAccountSettingsService.ChangePassword`
- `PasswordChangeService`
- `PasswordChangeViewModel`
- `PasswordChangeDialogView`
- `SettingsViewModel`
- `SettingsPanel`

## Nota
Endpoint `accountsettings`. Cierra las demás sesiones de la cuenta y no manda el aviso por correo de RN-05 (T-36a). Lo que eligió Claude está en D-121a.

Revisión de diciembre, PR Arclyne/bastion#125, fusionado el 2027-01-02: todo se guarda junto y acertar borra los errores (D-358j), sale el aviso por correo de RN-05 (D-359j) y los rechazos quedan en el registro (D-360j, script 26). El teclado funciona en la ventana. También pedirá el código del segundo factor, si está activo (D-408a); falta construirlo (T-120j). Lo que el documento dice distinto: T-279j.

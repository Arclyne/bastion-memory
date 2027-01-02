---
tipo: caso
id: CU-05
nombre: Activar el segundo factor
prioridad: Must
categoria: Obligatorio
estado: con código
decisiones: REQ D-28, D-098j, D-099j, D-119a, D-359j, D-361j, D-362j
verificado: 2026-11-27 (José: PR Arclyne/bastion#42 compilado, con sus pruebas y una prueba en vivo; main sigue sin este código); 2026-11-29 (Claude de Angel: nombres en Arclyne/bastion main b3b1275 y mapa regenerado desde ese commit; no se compiló, no se corrieron las pruebas ni se abrió el juego); 2026-12-31 (Claude de José: rama del PR Arclyne/bastion#126, compilada, con sus pruebas y probada en el juego; main sigue sin esos cambios)
---
# CU-05 · Activar el segundo factor
Fuente: `requisitos-bastion/casos/CU-05-activar-segundo-factor.tex` (no se copia).

Prototipo: canvas de alta fidelidad, página «06 · Ajustes», tarjetas a02, a07 (activar), a11 (flujo) y a17 (código equivocado) (D-119a). Se abre desde la fila de Cuenta en Ajustes (`SettingsPanel`, D-121a); el diálogo ya no tiene paso de resumen.

## Código
- `ITwoFactorService.IsTwoFactorEnabled`
- `ITwoFactorService.StartEnablingTwoFactor`
- `ITwoFactorService.CompleteEnablingTwoFactor`
- `ITwoFactorService.AbandonEnablingTwoFactor`
- `Bastion.Server.Application.Security`
- `Bastion.Server.Adapters.Security`
- `Bastion.Client.Screens.MainMenu.Security`

## Nota
PR Arclyne/bastion#42 (rama `feature/two-factor`), fusionado en main 05c564b el 2026-11-28. Google Authenticator (D-098j):
- en el servidor, `ITwoFactorService` en el endpoint `twofactor`;
- en el cliente, el diálogo de Ajustes con el QR (`TwoFactorSettingsDialogView`);
- en la base, el script `09_add_two_factor_key.sql` y la llave `Security:TwoFactorKey` en user-secrets.

José lo probó en vivo con un teléfono el 2026-11-27, sobre la rama del PR. Pruebas del TOTP, Base32 y AES-GCM fuera de la solución: T-23j.

Revisión de diciembre, PR Arclyne/bastion#126, fusionado el 2027-01-02: correo al activar (D-359j), estado real, tiempo que queda y textos nuevos (D-361j). Dos equipos a la vez ya no dejan una clave ajena. El QR más chico falta probarlo con un teléfono (T-280j).

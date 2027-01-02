---
tipo: caso
id: CU-06
nombre: Desactivar el segundo factor
prioridad: Must
categoria: Obligatorio
estado: con código
decisiones: REQ D-28, D-098j, D-100j, D-119a, D-359j, D-361j, D-362j
verificado: 2026-11-27 (José: PR Arclyne/bastion#42 compilado, con sus pruebas y una prueba en vivo; main sigue sin este código); 2026-11-29 (Claude de Angel: nombres en Arclyne/bastion main b3b1275 y mapa regenerado desde ese commit; no se compiló, no se corrieron las pruebas ni se abrió el juego); 2026-12-31 (Claude de José: rama del PR Arclyne/bastion#128, compilada, con sus pruebas y probada en el juego; main sigue sin esos cambios)
---
# CU-06 · Desactivar el segundo factor
Fuente: `requisitos-bastion/casos/CU-06-desactivar-segundo-factor.tex` (no se copia).

Prototipo: canvas de alta fidelidad, página «06 · Ajustes», tarjetas a02 y a07 (desactivar) (D-119a). Se abre desde la fila de Cuenta en Ajustes (`SettingsPanel`, D-121a); el diálogo ya no tiene paso de resumen.

## Código
- `ITwoFactorService.StartDisablingTwoFactor`
- `ITwoFactorService.CompleteDisablingTwoFactor`
- `ITwoFactorService.AbandonDisablingTwoFactor`
- `Bastion.Client.Screens.MainMenu.Security`

## Nota
PR Arclyne/bastion#42, fusionado en main 05c564b el 2026-11-28. Dos pasos, contraseña y luego código (D-098j), en el mismo diálogo de Ajustes que CU-05. José lo probó en vivo el 2026-11-27.

Al bloquear la cuenta se cierran sus sesiones (FA-04): desde el PR Arclyne/bastion#122, y con los códigos de Ajustes, desde el #128 (D-362j).

Revisión de diciembre, PR Arclyne/bastion#126 y #128, fusionados el 2027-01-02: si otro código por correo no sale, el anterior sirve (D-361j), y bloquear la cuenta con códigos cierra sus sesiones, como pide FA-04 (D-362j).

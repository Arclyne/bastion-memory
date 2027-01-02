---
tipo: caso
id: CU-01
nombre: Iniciar sesión
prioridad: Must
categoria: Obligatorio
estado: con código
decisiones: REQ D-01, REQ D-25, D-098j, D-099j, D-110j, D-121a, D-342j, D-343j, D-344j, D-345j, D-346j, D-347j, D-348j, D-349j, D-350j, D-351j, D-352j, D-369j, D-412j
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-11-28 (José: FA-08 en el PR Arclyne/bastion#44, probado en vivo); 2026-11-29 (Claude de Angel: nombres en Arclyne/bastion main b3b1275 y mapa regenerado desde ese commit; no se compiló, no se corrieron las pruebas ni se abrió el juego); 2026-12-08 (Claude de José: nombres de tipos en main d5ef255, que compila y pasa las 2,372 pruebas; prueba en vivo del 2026-12-04 en la bitácora 2026-12-08-jose); 2026-12-09 (Claude de José: nombres de tipos en main acf0f97 tras el PR #91, probado en el juego en su rama); 2026-12-10 (Claude de Angel: espacios de Application tras partir Accounts, D-304a, en la rama `split-accounts-folder` sobre main 7d6e112, sin fusionar; compila y pasan Application.Tests y Host.Tests); 2026-12-10 (Claude de Angel: espacios tras partir el proyecto por subfunción, D-306a, en la rama `split-accounts-folder` sobre main 7d6e112, sin fusionar; compila y pasan las pruebas de Client, Domain, Contracts, Application y Host); 2026-12-30 (Claude de José: el caso completo contra las ramas de los PR #121 y #122, compiladas, con sus pruebas sin Docker y probadas en el juego; main sigue sin esos cambios); 2026-12-31 (Claude de José: solo el texto de los códigos agotados, en la rama del PR Arclyne/bastion#128)
---
# CU-01 · Iniciar sesión
Fuente: `requisitos-bastion/casos/CU-01-iniciar-sesion.tex` (no se copia).

## Código
- `IAccountService.LogIn`
- `IAccountService.CompleteLogIn`
- `IAccountService.AbandonLogIn`
- `IAccountSettingsService.LogOut` (cerrar sesión, RN-17, desde Ajustes; D-121a)
- `LogoutService`
- `Bastion.Contracts.Accounts`
- `Bastion.Contracts.Accounts.Login`
- `Bastion.Server.Host.Accounts`
- `Bastion.Server.Application.Accounts`
- `Bastion.Server.Application.Accounts.Login`
- `Bastion.Server.Application.Accounts.TwoFactor`
- `Bastion.Domain.Accounts`
- `Bastion.Client.Networking.Accounts`
- `Bastion.Client.Networking.Accounts.Login`
- `Bastion.Client.Screens.Login`
- `LoginCodeView`
- `EmailVerificationView`
- `Bastion.Domain.Auditing`
- `Bastion.Server.Application.Auditing`

## Nota
FA-10 (segundo factor): PR Arclyne/bastion#42, fusionado en main 05c564b el 2026-11-28. `LogIn` responde `TwoFactorRequiredFault` sin abrir la sesión; `CompleteLogIn` y `AbandonLogIn` cierran el segundo paso en `LoginCodeView` (D-098j); el contador de fallos sigue D-099j.

FA-08 (cuenta pendiente): PR Arclyne/bastion#44, fusionado en main b3b1275 el 2026-11-28. Abre `EmailVerificationView` con el identificador escrito (D-110j).

Desde los PR Arclyne/bastion#69 a #73, un código del segundo factor equivocado responde `LoginCodeRejectedFault`. El PR Arclyne/bastion#80 simplificó cómo se abre la sesión al entrar con cuenta y como invitado (cambio de estructura). El PR Arclyne/bastion#83 cambia el estilo de la pantalla: una columna sobre el tablero, con un ojo para ver la contraseña y sin botón de salir.

Desde el PR Arclyne/bastion#91 (2026-12-09, T-98j), la contraseña equivocada que inicia el bloqueo responde `RestrictionReason.TooManyAttempts` y el cliente dice «Demasiados intentos»; mientras dure el bloqueo, cualquier contraseña recibe «Cuenta bloqueada por N minutos» ([[D-298j-demasiados-intentos-solo-sale-al-iniciar|D-298j]]). Los demás rechazos del inicio de sesión usan los textos genéricos de D-296j.

José probó los dos en vivo (bitácoras del 2026-11-27 y 2026-11-28). El 2026-12-04 se volvió a entrar en vivo sobre main d5ef255. Pendientes: T-21j; del FA-08, T-30j. En español los textos dicen «nombre de usuario» (D-122a).

Revisión completa de diciembre (Claude de José, 2026-12-28 a 2026-12-30): doce lotes en los PR Arclyne/bastion#121 (1 a 6, con el código por correo del #120) y Arclyne/bastion#122 (7 a 12), fusionados el 2027-01-02. Lo de arriba describe main hasta diciembre; estos PR cambiaron:
- el teclado del formulario, los avisos y qué se borra al fallar;
- las sanciones al entrar (D-345j), el límite de códigos (D-342j) y las contraseñas simultáneas (D-344j);
- un canal de avisos por sesión (D-348j), las sesiones vencidas (D-349j) y volver a la partida desde el menú (D-350j);
- la versión mínima del juego (D-351j).

Piden los scripts 22 a 25, en orden, y actualizar juntos el servidor y el juego. Documentos en `bastion2.0/context/revision-inicio-de-sesion/` y guía de estudio en `bastion2.0/context/guia-inicio-de-sesion/`. Falta anotar la contraseña correcta cuando el jugador se va antes del código (T-206j). Lo que CU-01 pide y el juego no hace está en T-276j.

Al agotar los códigos pide volver a iniciar sesión (D-412j, PR Arclyne/bastion#134, sin fusionar); en main todavía pide intentar más tarde. Los códigos equivocados al entrar bloquean la cuenta, pero no cierran sesiones (D-362j).

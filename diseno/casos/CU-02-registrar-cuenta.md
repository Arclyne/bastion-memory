---
tipo: caso
id: CU-02
nombre: Registrar cuenta
prioridad: Must
categoria: Obligatorio
estado: con código
decisiones: REQ D-02, REQ D-06, REQ D-25, D-109j, D-110j, D-111j, D-112j, D-113j, D-114j
verificado: 2026-11-28 (José: PR Arclyne/bastion#44 compilado, con sus pruebas y una prueba en vivo con dos clientes; main 034adc9 sigue sin este código); 2026-11-29 (Claude de Angel: nombres en Arclyne/bastion main b3b1275 y mapa regenerado desde ese commit; no se compiló, no se corrieron las pruebas ni se abrió el juego)
---
# CU-02 · Registrar cuenta
Fuente: `requisitos-bastion/casos/CU-02-registrar-cuenta.tex` (no se copia).

## Código
- `IRegistrationService.Register`
- `IRegistrationService.VerifyEmail`
- `IRegistrationService.ResendVerificationCode`
- `Bastion.Contracts.Registrations`
- `Bastion.Server.Host.Registrations`
- `Bastion.Server.Application.Registrations`
- `Bastion.Server.Adapters.Mail`
- `Bastion.Client.Networking.Registrations`
- `Bastion.Client.Screens.Registration`
- `RegistrationView`
- `EmailVerificationView`

## Nota
PR Arclyne/bastion#44 (rama `feature/registration`), fusionado en main b3b1275 el 2026-11-28 por José:
- en el cliente, el cuestionario `RegistrationView` (D-109j) y la verificación `EmailVerificationView` (D-110j), que también abre el inicio de sesión con una cuenta pendiente (CU-01 FA-08);
- en la red, `IRegistrationService` en el endpoint `registrations` (D-113j);
- en el servidor, `AccountRegistrationService`, el correo con MailKit (D-111j) y los códigos en `VerificationCode` (D-112j);
- en la base, el script `10_allow_repeated_registration_codes.sql` (D-112j).

Para arrancar el servidor, cada computadora necesita:
- correr el script 10;
- la llave `Security:VerificationCodeKey` en user-secrets (Base64 de al menos 32 bytes);
- la sección `Mail`. En Development basta el modo carpeta en `appsettings.Development.json`, que el repositorio ignora; el texto está en la descripción del PR.

José lo probó en vivo el 2026-11-28 sobre la rama del PR, con el alta completa y una partida después; no se ha probado sobre main. Lo que faltó probar está en T-29j, lo pendiente en T-30j, y en español los textos dicen «nombre de usuario» (D-122a). `diseno/protocolo.md` aún no incluye `IRegistrationService`.

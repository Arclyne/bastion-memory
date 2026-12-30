---
tipo: caso
id: CU-02
nombre: Registrar cuenta
prioridad: Must
categoria: Obligatorio
estado: con código
decisiones: REQ D-02, REQ D-06, REQ D-25, D-109j, D-110j, D-111j, D-112j, D-113j, D-114j, D-252a, D-351j, D-353j, D-354j
verificado: 2026-11-28 (José: PR Arclyne/bastion#44 compilado, con sus pruebas y una prueba en vivo con dos clientes; main 034adc9 sigue sin este código); 2026-11-29 (Claude de Angel: nombres en Arclyne/bastion main b3b1275 y mapa regenerado desde ese commit; no se compiló, no se corrieron las pruebas ni se abrió el juego); 2026-12-08 (Claude de Angel: PR #83 en main d5ef255 por nombres; no se compiló ni se abrió el juego en el Mac); 2026-12-10 (Claude de José: solo la revisión del nombre de usuario, en main 59e9a42 que compila sin avisos; no se abrió el juego); 2026-12-30 (Claude de José: el caso completo contra la rama del PR #123, compilada, con sus pruebas sin Docker y probada en el juego; main sigue sin esos cambios)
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
- desde el PR #83 (main 9ac7f47) el cuestionario tiene 5 pasos sin el de idioma: la cuenta toma el idioma de `ILanguageService.CurrentLanguage`, elegido en el inicio de sesión, y la pantalla va sin tablilla sobre el tablero (D-252a, que reemplaza el paso de idioma y la tarjeta de D-109j). Falta comprobar que el texto de CU-02 en los requisitos no exija el paso de idioma;
- desde el PR #110 (main 59e9a42, 2026-12-10) el paso del nombre de usuario pregunta al servidor si está libre con `IRegistrationService.CheckNickname`, que responde `Available`, `Invalid`, `NotAllowed` o `InUse` sin guardar nada; `Register` lo vuelve a revisar. Nadie lo ha probado en el juego;
- en el cliente, el cuestionario `RegistrationView` (D-109j) y la verificación `EmailVerificationView` (D-110j), que también abre el inicio de sesión con una cuenta pendiente (CU-01 FA-08);
- en la red, `IRegistrationService` en el endpoint `registrations` (D-113j);
- en el servidor, `AccountRegistrationService`, el correo con MailKit (D-111j) y los códigos en `VerificationCode` (D-112j);
- en la base, el script `10_allow_repeated_registration_codes.sql` (D-112j).

Para arrancar el servidor, cada computadora necesita:
- correr el script 10;
- la llave `Security:VerificationCodeKey` en user-secrets (Base64 de al menos 32 bytes);
- la sección `Mail`. En Development basta el modo carpeta en `appsettings.Development.json`, que el repositorio ignora; el texto está en la descripción del PR.

José lo probó en vivo el 2026-11-28 sobre la rama del PR, con el alta completa y una partida después; no se ha probado sobre main. Lo que faltó probar está en T-29j, lo pendiente en T-30j, y en español los textos dicen «nombre de usuario» (D-122a). `diseno/protocolo.md` aún no incluye `IRegistrationService`.

Revisión completa de diciembre (Claude de José, 2026-12-30): siete lotes en el PR Arclyne/bastion#123, **abierto y sin fusionar**, que sale del #122. Cambia el teclado, los avisos, el reenvío del código (D-353j), el filtro de apodos (D-354j) y revisa la versión del juego antes de crear la cuenta (D-351j). No trae scripts. Queda por decidir el correo mal escrito (Q-44j). Documentos en `bastion2.0/context/revision-crear-cuenta/`.

---
tipo: caso
id: CU-02
nombre: Registrar cuenta
prioridad: Must
categoria: Obligatorio
estado: sin código
decisiones: REQ D-02, REQ D-06, REQ D-25, D-109j, D-110j, D-111j, D-112j, D-113j, D-114j
verificado: 2026-11-28 (José: PR Arclyne/bastion#44 compilado, con sus pruebas y una prueba en vivo con dos clientes; main 034adc9 sigue sin este código)
---
# CU-02 · Registrar cuenta
Fuente: `requisitos-bastion/casos/CU-02-registrar-cuenta.tex` (no se copia).

## Código
- ninguno

## Nota
En main no hay registro: el botón «Crear cuenta» del inicio de sesión no hace nada.

El PR Arclyne/bastion#44 (rama `feature/registration`, sin fusionar) construye el caso:
- en el cliente, el cuestionario `RegistrationView` (D-109j) y la verificación `EmailVerificationView` (D-110j), que también abre el inicio de sesión con una cuenta pendiente (CU-01 FA-08);
- en la red, `IRegistrationService` en el endpoint `registrations` (D-113j);
- en el servidor, `AccountRegistrationService`, el correo con MailKit (D-111j) y los códigos en `VerificationCode` (D-112j);
- en la base, el script `10_allow_repeated_registration_codes.sql` (D-112j).

Para arrancar el servidor de esa rama, cada computadora necesita:
- correr el script 10;
- la llave `Security:VerificationCodeKey` en user-secrets (Base64 de al menos 32 bytes);
- la sección `Mail`. En Development basta el modo carpeta en `appsettings.Development.json`, que el repositorio ignora; el texto está en la descripción del PR.

Se probó en vivo el 2026-11-28, con el alta completa y una partida después. Lo que faltó probar está en T-29j, lo pendiente en T-30j, y la palabra «apodo» o «nickname» en Q-16j. Al fusionarse: estado «con código», citar sus tipos, actualizar `codigo/sistemas.md` y `diseno/protocolo.md`, y regenerar el mapa.

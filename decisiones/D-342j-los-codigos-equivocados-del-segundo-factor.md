---
tipo: decision
id: D-342j
fecha: 2026-12-29
autor: jose
estado: vigente
tema: seguridad
---
# D-342j · Los códigos equivocados del segundo factor se cuentan en la cuenta
- Jose decidió (2026-12-29, «no se quiere permitir que se pueda spammear códigos al azar por fuerza bruta, por lo que se tendría que poner un límite»; opción A):
  - los códigos equivocados se cuentan en la cuenta durante 24 horas, no en cada paso; cada tres suman un fallo de inicio de sesión para el bloqueo escalonado;
  - los de la aplicación y los del correo suman juntos, y un código aceptado de cualquiera de los dos pone la cuenta en cero.
- porqué: con el conteo por paso, quien sabía la contraseña empezaba de nuevo y tenía intentos gratis. Medido en copias: de 7,200 códigos en dos horas sin bloqueo se pasa a 96 el primer día. Técnica: límite de fallos por cuenta (NIST SP 800-63B).
- amplía [[D-099j-con-segundo-factor-el-contador-de|D-099j]], que sigue vigente. Responde la pregunta de cómo contar los códigos entre pasos, con su opción D.
- descartado: pasar los fallos al paso siguiente (se evade al cancelar), contar cada código como una contraseña mala y el limitador de .NET (se reinicia con el servidor).
- dónde vive: PR Arclyne/bastion#121, fusionado el 2027-01-02; script 23. Detalle en `bastion2.0/context/revision-inicio-de-sesion/08-lote-6-codigo.md`.

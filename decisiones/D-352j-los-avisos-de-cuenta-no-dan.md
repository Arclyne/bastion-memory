---
tipo: decision
id: D-352j
fecha: 2026-12-29
autor: jose
estado: vigente
tema: interfaz
---
# D-352j · Los avisos de cuenta no dan intentos restantes ni código de incidencia
- Jose decidió (2026-12-29, «solo la 4, las otras no veo necesidad de darles demasiada información»). No se hacen:
  - explicar en el aviso de bloqueo que el bloqueo protege la cuenta;
  - avisar antes del último código del segundo factor, ni con número ni sin él;
  - mostrar el código de incidencia en «Algo salió mal».
- sigue el criterio de [[D-296j-la-propuesta-de-mensajes-del-cliente|D-296j]]. Responde la pregunta de si se muestran los intentos que quedan.
- los casos de uso piden mostrar esos datos (CU-01 FA-15 y sus excepciones); falta corregirlos.
- sí se agregó cuánto tiempo queda para escribir el código, porque el plazo vence sin que el jugador haga nada.
- dónde vive: PR Arclyne/bastion#122, fusionado el 2027-01-02. Detalle en `bastion2.0/context/revision-inicio-de-sesion/14-lote-10-mensajes.md`.

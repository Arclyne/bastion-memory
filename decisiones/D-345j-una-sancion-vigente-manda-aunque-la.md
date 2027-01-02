---
tipo: decision
id: D-345j
fecha: 2026-12-29
autor: jose
estado: vigente
tema: reglas
---
# D-345j · Una sanción vigente manda aunque la cuenta diga activa
- Jose decidió (2026-12-29, opción A de la decisión 2):
  - al entrar siempre se consultan las sanciones; si hay una vigente y la cuenta dice activa, se corrige el estado y se rechaza la entrada. También se revisan antes de abrir la sesión con un código;
  - el jugador suspendido ve hasta cuándo, y el expulsado, que es definitivo.
- porqué: había tres caminos por los que un sancionado podía entrar.
- descartado: apartar la fila de la cuenta durante toda la entrada, y `ExecuteUpdate` con condición.
- dónde vive: PR Arclyne/bastion#121, fusionado el 2027-01-02. Detalle en `bastion2.0/context/revision-inicio-de-sesion/05-lote-3-codigo.md` y `06-lote-4-codigo.md`.

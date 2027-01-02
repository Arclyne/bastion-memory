---
tipo: decision
id: D-346j
fecha: 2026-12-29
autor: jose
estado: vigente
tema: construir
---
# D-346j · El cliente no puede crear una sesión sin token o sin apodo
- Jose decidió (2026-12-29, «La 2C»): la regla vive en la propia sesión del cliente, que rechaza un token o un apodo vacíos; el cliente de red traduce ese error a «Algo salió mal».
- porqué: así nadie puede crear una sesión incompleta, venga de donde venga.
- descartado: revisarlo solo en el método que recibe la respuesta (opción 2A, la que Claude recomendaba por ser más corta).
- en el mismo lote: el código vencido queda anotado como segundo factor fallido, y se quitó el tope de largo del apodo al entrar.
- dónde vive: PR Arclyne/bastion#121, fusionado el 2027-01-02. Detalle en `bastion2.0/context/revision-inicio-de-sesion/07-lote-5-codigo.md`.

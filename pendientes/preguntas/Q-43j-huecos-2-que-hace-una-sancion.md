---
tipo: pregunta
id: Q-43j
fecha: 2026-12-25
autor: jose
estado: abierta
grupo: proyecto
---
# Q-43j · Huecos 2: qué hace una sanción con la foto y los enlaces del perfil
Qué hay que decidir: al reportar, el motivo «Nombre inapropiado» dice «Su nombre o su perfil ofende», pero ninguna sanción toca foto, enlaces ni apodo, y CU-27 RN-04 dice que no hay moderador que los quite (la vía de T-45a). ¿Qué se hace?
- A. Un strike con ese motivo vuelve la foto al icono y quita los enlaces; el jugador puede poner otros después. El apodo queda igual por ahora.
- B. Dejar el perfil como está y cambiar la pista a «Su nombre ofende», para no prometer nada del perfil.
- C. Agregar un motivo propio «Foto o enlaces ofensivos» que haga lo de A, y dejar «Nombre inapropiado» solo para el apodo.

Recomendación de Claude (sin aprobar): A, porque es lo que hoy promete la pista y no requiere moderador; C si el equipo quiere distinguir el motivo en la bitácora.

Qué se sabe (segunda revisión de huecos, caso 49, confirmado por Fable en main 42f324ec): el strike no mira el motivo (`StrikePolicy.cs:20-24`; `PlayerReportService.cs:197-222`); suspendido o baneado, la foto y la tarjeta se ocultan, pero reaparecen iguales al volver (`ProfilePhotoService.cs:83`; `ProfileQueryService.cs:97`). Queda abierto qué hacer con un apodo ofensivo, que el jugador no puede cambiar.

Bloquea: T-270j.

---
tipo: decision
id: D-148a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: reglas
---
# D-148a · La búsqueda clasificatoria elige modo y reloj en una hoja y la estadística suma el cambio de elo
- Angel decidió (2026-11-30): construir la búsqueda por modo y reloj (CU-09 pasos 1 a 3 y 11 a 12) con el elo por parejas de [[D-147a-el-elo-de-cuatro-jugadores-se|D-147a]].
- Claude eligió (sin aprobar):
  - «Buscar partida» abre una hoja sobre el menú con los tres modos y los tres relojes, con la última elección preseleccionada; la elección se guarda en `search.txt`, junto a `language.txt` (CU-09 RN-05); desde D-156a se guarda por cuenta en `search-<apodo>.txt`. «Buscar de nuevo» desde la tablilla de fin usa la elección guardada sin abrir la hoja. El menú y el panel de búsqueda muestran la elección («Rápida 7×7 · 3 min»).
  - La hoja reutiliza las tarjetas de modo y reloj de la sala (`OptionCardFactory`); los relojes ofrecidos viven en `MatchClockPolicy.ClockMinuteOptions`, compartidos por salas y búsqueda.
  - Un reloj que no sea 3, 5 o 10, o un modo desconocido, se rechaza con `SearchRejectionReason.InvalidOptions`. Un modo inactivo no se revisa al entrar a la cola: ya lo rechaza la creación de la partida (`RankedMatchCreator`).
  - `ModeStatistic.RecordMatch` suma el cambio de elo de la partida en vez de copiar el elo final. En cuatro jugadores quien termina antes puede volver a buscar mientras su partida sigue (la participación ya terminó); copiar el elo final borraría lo ganado en la otra partida. Fable 5.2 lo detectó como asesor.
  - La vista previa de abandonar una clasificatoria de cuatro que sigue muestra el elo de quien sale: pierde contra los que siguen y gana a los que ya salieron, así que su elo ya está decidido.
- porqué: CU-09 pide elegir modo y reloj y recordarlos en el cliente; el resto sale de reglas ya decididas.
- descartado: bloquear la búsqueda hasta que cierre toda la partida de cuatro (castiga a quien terminó primero); revisar el modo activo al entrar a la cola (consulta repetida); una pantalla completa de modos (la hoja basta para elegir y es lo que hace la sala).
- dónde vive: main desde el PR Arclyne/bastion#54 (f7aa741). José no lo ha visto.

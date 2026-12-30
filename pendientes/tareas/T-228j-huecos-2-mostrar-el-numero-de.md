---
tipo: tarea
id: T-228j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-228j · Huecos 2: mostrar el número de incidencia en las fallas técnicas
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/34-transversal-base-caida.md`, H1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, común cuando la base falla
- qué pasa: el servidor crea un identificador de incidencia para cada falla técnica y lo manda al cliente, pero el cliente lo convierte en `ServerErrorException` sin exponerlo y solo lo escribe en su bitácora; ningún texto lo muestra. El jugador lee «Algo salió mal» y no tiene nada que reportar.
- qué piden los casos de uso: CU-21, CU-24 y CU-27 EX-01 y casi todos los demás (CU-01, 02, 07, 08, 22, 25, 26) piden mostrar el identificador. En el vault solo está para el registro ([[T-30j-pendientes-menores-del-registro|T-30j]]) y el cierre de partida ([[T-141j-huecos-mostrar-bien-el-cierre-pendiente|T-141j]], [[D-117a-el-cierre-que-falla-se-reintenta|D-117a]]).
- propuesta (Claude eligió, sin aprobar): que `ServerErrorException` lleve el identificador y que los textos de falla técnica tengan una segunda línea «Código de incidencia: {0}».
- código (desde `bastion/src/`): `Bastion.Server.Host/Common/ServiceFailureHandler.cs:59-63`; `Bastion.Client.Networking/Channels/ServiceFailureTranslator.cs:18`; `Bastion.Client/Program.cs:47-55`.
- avance (José, 2026-12-29): descartado en el inicio de sesión y el registro ([[D-352j-los-avisos-de-cuenta-no-dan|D-352j]]); sin decidir en las demás pantallas.
- hecho cuando: toda falla técnica muestra el identificador que pide su caso de uso
- bloqueada por: nada

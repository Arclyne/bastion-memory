---
tipo: tarea
id: T-93j
fecha: 2026-12-08
autor: jose
estado: pendiente
grupo: construir
---
# T-93j · Probar contra SQL Server las consultas que guardan reglas del juego
- para: el equipo, cuando toque probar los adaptadores de EF Core ([[D-254a-cada-capa-se-prueba-aislada-con|D-254a]] los dejó para después). Decisión: D-255j.
- qué: probar contra SQL Server las consultas que guardan reglas del juego. Los casos marcados con * eran pruebas de Application que se quitaron al volver stubs sus fakes (D-255j, D-261j):
  - `ReportRepository`: el mismo par en la misma partida*, en la misma sala, o sin partida ni sala dos veces en 24 horas*; los reportes del jugador en las últimas 24 horas;
  - `AccessLogRepository`: solo entradas de invitado*, de la misma IP*, y después del inicio de la ventana (una entrada de hace justo una hora ya no cuenta*);
  - `VerificationCodeRepository`: solo códigos pendientes, por hash o cuenta y propósito (uno usado o invalidado ya no sale*);
  - `SessionRepository`: solo sesiones sin `EndedAt`;
  - `AccountRepository.SearchPlayerIdentities`: prefijo sin importar mayúsculas ni acentos («riv», «peó»), orden por apodo, límite y solo cuentas registradas y activas;
  - `MessageRepository`: solo el canal de amigos, la conversación en orden con los últimos mensajes*, el último por compañero* y los no leídos que recibió*;
  - ranking calificado y su desempate (`ModeStatisticRepository`), amigos sin cuentas borradas (`FriendshipRepository`) y partidas sin reloj o con un jugador ausente (`MatchRepository`).
- porqué: [Choosing a testing strategy](https://learn.microsoft.com/en-us/ef/core/testing/choosing-a-testing-strategy), «Repository pattern»: esas consultas solo se prueban contra la base real.
- hecho cuando: cada consulta tiene su prueba contra una base SQL Server de prueba.
- bloqueada por: decidir cómo levantar esa base en las pruebas (paquete o contenedor nuevo; pide el visto bueno del equipo).

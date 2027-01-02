---
tipo: tarea
id: T-180j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-180j · Huecos 2: avisar al volver que la oferta de tablas se rechazó o caducó
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/05-partida-estado-viejo.md`, H1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja, poco probable
- qué pasa: si el rival rechaza la oferta de tablas del jugador, o la oferta caduca porque el rival jugó, mientras el jugador está desconectado, al volver el indicador se apaga sin decir nada. No sale «{0} rechazó las tablas.» ni «La oferta de tablas se retiró: {0} jugó.», porque el estado de «volver» solo trae la oferta pendiente. El botón pasa de «Tablas ofrecidas» a la cuenta de jugadas.
- qué pide el caso de uso: CU-15 FA-05 paso 3 y FA-06.
- código (desde `bastion/src/`): `Bastion.Contracts/Matches/MatchSnapshot.cs:36-40`; `Bastion.Server.Host/Matches/MatchSnapshotTranslator.cs:145-155`; `Bastion.Client/Screens/Matches/Draws/MatchDrawViewModel.cs:351-366, 435-446`; `Bastion.Domain/Matches/Match.cs:297-311`.
- avance (2027-01-02): la revisión de la reconexión propone dejarla como está, porque al volver el botón ya deja ofrecer otra. Falta decidirlo.
- hecho cuando: al volver, el jugador sabe qué pasó con su oferta
- bloqueada por: nada

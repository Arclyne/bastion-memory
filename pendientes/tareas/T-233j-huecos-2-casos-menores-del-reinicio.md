---
tipo: tarea
id: T-233j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-233j · Huecos 2: casos menores del reinicio del servidor
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/32-transversal-reinicio.md`, H2 y H4); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- «visto por última vez» solo se escribe al quitar el canal; si el servidor muere, nadie lo escribe ni se corrige al arrancar, y los amigos ven la hora de la desconexión anterior o «Desconectado». En una parada limpia también puede saltarse (`Bastion.Server.Application/Friends/Presence/FriendPresenceService.cs:49`; `Bastion.Server.Host/Friends/FriendPresenceReporter.cs:56-60`).
- el servidor corre en una consola sin servicio de Windows ni reinicio automático (`Bastion.Server.Host/Program.cs:72-74`; `bastion2.0/servidor-vm/4-iniciar-servidor.ps1`). El SAD lo acepta (R-04), pero junto con [[T-197j-huecos-2-que-los-servicios-de|T-197j]] una excepción de fondo deja el juego caído hasta que alguien mire la consola.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada

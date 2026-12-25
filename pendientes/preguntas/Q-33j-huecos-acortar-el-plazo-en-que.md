---
tipo: pregunta
id: Q-33j
fecha: 2026-12-24
autor: jose
estado: abierta
grupo: proyecto
---
# Q-33j · Huecos: acortar el plazo en que el servidor nota una caída de red
- qué hay que decidir: hoy el canal de avisos vence a los 3 minutos sin actividad y la señal de vida va en un solo sentido. Opción A: que el servidor note la falta de señal de vida en unos 60 s, menos que el reloj más corto. Opción B: aceptar el retraso y anotarlo junto a la regla de desconexión.
- qué se sabe: `Bastion.Server.Host/ServiceBindings.cs:11, 33-36`; `Bastion.Contracts/Sessions/ISessionService.cs:25-26`; D-287j dice que la caída real de la red no se probó; D-278j.
- bloquea: [[T-146j-huecos-notar-a-tiempo-la-caida|T-146j]].

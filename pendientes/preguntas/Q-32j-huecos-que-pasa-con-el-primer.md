---
tipo: pregunta
id: Q-32j
fecha: 2026-12-24
autor: jose
estado: abierta
grupo: proyecto
---
# Q-32j · Huecos: qué pasa con el primer equipo cuando la cuenta entra en otro
- qué hay que decidir: Opción A: el segundo inicio de sesión cierra la sesión del primero y se lo dice. Opción B: el primero sigue abierto, se entera y puede retomar con «Usar este equipo». Opción C: dejarlo como está y solo avisar.
- qué se sabe: hay un canal de avisos por cuenta y gana el último (`Bastion.Server.Host/Sessions/NotificationChannelRegistry.cs:87-115`); D-093a solo cubre la partida.
- bloquea: [[T-110j-huecos-avisar-al-equipo-que-se|T-110j]] y [[T-148j-huecos-que-un-equipo-olvidado-no|T-148j]].

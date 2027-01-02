---
tipo: pregunta
id: Q-33j
fecha: 2026-12-24
autor: jose
estado: contestada por D-411a
grupo: proyecto
---
# Q-33j · Huecos: acortar el plazo en que el servidor nota una caída de red
- **Contestada** (2027-01-02): una señal cada 15 segundos y 45 de silencio ([[D-411a-senal-cada-15-segundos-y-45|D-411a]]). El archivo se borra con la [[T-304j-angel-quitar-los-enlaces-a-cuatro|T-304j]].
- qué hay que decidir: hoy el canal de avisos vence a los 3 minutos sin actividad y la señal de vida va en un solo sentido. Opción A: que el servidor note la falta de señal de vida en unos 60 s, menos que el reloj más corto. Opción B: aceptar el retraso y anotarlo junto a la regla de desconexión.
- qué se sabe: `Bastion.Server.Host/ServiceBindings.cs:11, 33-36`; `Bastion.Contracts/Sessions/ISessionService.cs:25-26`; D-287j dice que la caída real de la red no se probó; D-278j.
- qué eligió Jose (2027-01-02): que el juego mande una señal cada 15 segundos, que el servidor la conteste y que dé la conexión por perdida a los 45 de silencio. Falta que Angel confirme los tiempos.
- dónde vive: el PR Arclyne/bastion#133, abierto y sin fusionar, cuya descripción se lo pregunta a Angel ([[D-402j-una-senal-cada-15-segundos-y|D-402j]]; lote 5 de la reconexión, `bastion2.0/context/revision-reconexion/07-lote-5-codigo.md`).
- qué se midió en el juego con la red congelada en el turno propio: antes, el servidor tardó 2 minutos y 53 segundos en notarlo, y la partida de tres minutos se perdió por tiempo; ahora tarda entre 33 y 44 segundos, y el juego, entre 23 y 26.
- consecuencia: hay que actualizar juntos el juego y el servidor; el servidor nuevo desconecta a un juego anterior cada 45 segundos.
- bloquea: [[T-146j-huecos-notar-a-tiempo-la-caida|T-146j]].

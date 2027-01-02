---
tipo: decision
id: D-395j
fecha: 2027-01-02
autor: jose
estado: vigente
tema: interfaz
---
# D-395j · El botón de tablas cuenta desde la oferta y dos textos del final cambian
- Jose aprobó el lote 4 del final de la partida y escribió el segundo texto (2027-01-01):
  - «1 jugada», en vez de «1 jugadas», en el resumen.
  - «Lo sentimos, hubo un error inesperado que no nos permitió recalcular tu elo.», al abandonar, si no se pudo calcular. Antes decía «Vas a perder elo.» (D-296j).
- el botón de tablas cuenta las cinco jugadas desde la oferta, igual que el servidor.
- visto en el juego en español y en inglés, también en la ventana más chica.
- límites: el texto del elo sale también en una partida privada, donde el elo no cambia; en la ventana más chica el aviso de tablas todavía tapa el reloj unos segundos.
- dónde vive: el PR Arclyne/bastion#132, fusionado el 2027-01-02 (commit de la rama `match-draw-button`). Detalle en `bastion2.0/context/revision-final-partida/06-lote-4-codigo.md`.

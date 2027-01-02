---
tipo: decision
id: D-400j
fecha: 2027-01-02
autor: jose
estado: vigente
tema: interfaz
---
# D-400j · Conexión perdida dice de quién es el turno y deja salir después de un minuto
- Jose aprobó el lote 3 de la reconexión y sus dos textos (2027-01-02):
  - «La partida sigue en curso.», en el turno del rival y en «Volviendo a tu partida».
  - «La partida pudo terminar sin ti.», después de un minuto, con el botón «Ir al menú».
- en el turno propio sigue «Tu reloj sigue corriendo.».
- porqué: la pantalla siempre decía que el reloj corría y no tenía salida.
- «Volviste a la partida.» es más angosto y ya no tapa el reloj.
- visto en el juego en español y en inglés; el de un minuto, también en la ventana más chica.
- límite: con la red congelada, el botón puede tardar hasta veinte segundos después del minuto.
- dónde vive: el PR Arclyne/bastion#133, fusionado el 2027-01-02 (commit de la rama `match-lost-connection`; el ancho del aviso, en `match-missed-result`). Detalle en `bastion2.0/context/revision-reconexion/05-lote-3-codigo.md`.

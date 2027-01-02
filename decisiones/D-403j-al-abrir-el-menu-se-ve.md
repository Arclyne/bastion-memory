---
tipo: decision
id: D-403j
fecha: 2027-01-02
autor: jose
estado: vigente
tema: interfaz
---
# D-403j · Al abrir el menú se ve el resultado de la partida que terminó sin ti
- Jose aprobó la opción A del lote 6 de la reconexión (2027-01-02). Cambia lo que Claude había elegido en [[D-093a-la-reconexion-se-arma-con-la|D-093a]]: no decir nada.
- si la partida terminó con el jugador desconectado, el menú abre la pantalla de resultado de siempre, una sola vez y durante 24 horas desde que se desconectó.
- con el menú ya abierto sale al volver la red, si no está buscando partida ni en una sala.
- en una partida de cuatro, quien vuelve a tiempo ve quién salió y por qué.
- alternativas: un aviso corto en el menú; una bandeja de avisos, que pide una tabla y una pantalla nuevas.
- visto en el juego, también en una de cuatro, y comprobado con una base real temporal. No se vio en una clasificatoria, en inglés ni con una búsqueda o una sala abiertas.
- límites: el primer día salen también finales que el jugador ya había visto, porque el servidor anterior no lo anotaba; sale uno a la vez, primero el más reciente.
- no necesita script: usa `Participation.IsConnected` y `DisconnectedAt`.
- dónde vive: el PR Arclyne/bastion#133, fusionado el 2027-01-02 (commit de la rama `match-missed-result`). Detalle en `bastion2.0/context/revision-reconexion/08-lote-6-codigo.md`.

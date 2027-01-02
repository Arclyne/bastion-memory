---
tipo: decision
id: D-399j
fecha: 2027-01-02
autor: jose
estado: vigente
tema: red
---
# D-399j · El juego vuelve solo a la partida sin quitársela al equipo que el jugador eligió
- Jose aprobó los lotes 1 y 2 de la reconexión (2027-01-02).
- durante el primer minuto el juego intenta volver cada cinco segundos desde el cuarto intento, en la partida y en el menú. Antes no lo intentaba entre los segundos 37 y 67.
- al entrar al tablero, y cuando la espera de un rival llega a 0:00 sin que pase nada, el juego pregunta cómo va la partida.
- volver por su cuenta usa `ResumeMatch`; `RejoinMatch` queda para cuando el jugador lo elige. Si siguió en otro equipo, ese equipo conserva la partida y el primero enseña «Sigues en otro dispositivo».
- cerrar la ventana del equipo que ya no juega, o durante un corte, no pregunta si abandona.
- porqué: quien recuperaba la red dentro del minuto llegaba tarde, y un equipo olvidado quitaba la partida al recuperar la red.
- visto en el juego: un corte de 46 segundos, entrar mientras el rival mueve y la misma cuenta en dos equipos.
- límite: abrir el juego desde cero en el equipo olvidado sí toma la partida, porque alguien tuvo que iniciar sesión ahí.
- consecuencia: hay que actualizar juntos el juego y el servidor; un juego nuevo no puede volver a la partida con un servidor anterior.
- dónde vive: el PR Arclyne/bastion#133, abierto y sin fusionar (commit de la rama `match-return`); va después del #132. Detalle en `bastion2.0/context/revision-reconexion/03-lote-1-codigo.md` y `04-lote-2-codigo.md`.

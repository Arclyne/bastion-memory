---
tipo: decision
id: D-401j
fecha: 2027-01-02
autor: jose
estado: vigente
tema: arquitectura
---
# D-401j · El servidor insiste en anotar quién se desconectó y en retomar las partidas
- Jose aprobó el lote 4 de la reconexión (2027-01-02).
- si la base falla al anotar una desconexión, o al retomar las partidas cuando arranca el servidor, lo intenta cada segundo hasta lograrlo.
- mientras no las retome, nadie puede jugarlas y no se revisa ningún reloj.
- porqué: se intentaba una sola vez; el rival no recibía el aviso y se cobraba el tiempo que el servidor estuvo apagado.
- visto en el juego con copias del servidor que se quedan sin base, y comprobado con una base real temporal. El arranque sin base no se repitió con el código anterior.
- límites: la bitácora guarda un error por segundo mientras no pueda; una partida creada en esos segundos espera a que se retomen las demás, con su reloj corriendo.
- dónde vive: el PR Arclyne/bastion#133, fusionado el 2027-01-02 (commit de la rama `match-connection-records`). Detalle en `bastion2.0/context/revision-reconexion/06-lote-4-codigo.md`.

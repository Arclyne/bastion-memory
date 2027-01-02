---
tipo: decision
id: D-385j
fecha: 2027-01-01
autor: jose
estado: vigente
tema: red
---
# D-385j · La sala guarda la plaza un minuto si se corta la conexión
- Jose aprobó la opción A del lote 8 (2027-01-01): el servidor guarda la plaza sesenta segundos. Los demás ven «Reconectando...» y la partida no puede empezar. Si no vuelve, la plaza se libera; si era el anfitrión, la sala pasa a alguien conectado.
- porqué: CU-10 pide esos sesenta segundos, y un corte de un segundo sacaba al jugador de la sala.
- cerrar sesión libera la plaza en ese momento.
- el juego intenta volver cada diez segundos durante casi todo el primer minuto. Con las esperas anteriores, un corte de 40 segundos perdía la plaza aunque la red ya hubiera vuelto.
- corrección (2027-01-02): dentro de una partida las esperas eran otras. Son las mismas desde el PR Arclyne/bastion#133, fusionado el 2027-01-02 ([[D-399j-el-juego-vuelve-solo-a-la|D-399j]]).
- límite: cerrar la ventana del juego se ve igual que un corte, así que los demás esperan el minuto. Los demás límites están en el documento del lote.
- visto en el juego con cortes de 15, 42, 50, 65 y 68 segundos.
- dónde vive: el PR Arclyne/bastion#130, fusionado el 2027-01-02 (rama `private-rooms`, commit del lote 8). Detalle en `bastion2.0/context/revision-salas/10-lote-8-codigo.md`.

---
tipo: decision
id: D-380j
fecha: 2027-01-01
autor: jose
estado: vigente
tema: red
---
# D-380j · Salir de la sala espera la respuesta del servidor
- Jose aprobó la opción A del lote 3 (2027-01-01): la sala se queda en pantalla hasta que el servidor confirma la salida. Se intenta hasta tres veces; si no se puede, sale «No pudimos sacarte de la sala. Inténtalo de nuevo.».
- porqué: «Salir» no esperaba respuesta. Si se perdía, el servidor te seguía teniendo en la sala y rechazaba la siguiente.
- cada cambio de la sala lleva un número, y el juego ignora los avisos atrasados.
- cambia el contrato (`LeaveRoom` ya no es de un solo sentido): el servidor y el juego se actualizan juntos.
- límite: si la red se congela, el aviso puede tardar cerca de un minuto.
- visto en el juego con la red cortada, congelada y de vuelta.
- dónde vive: el PR Arclyne/bastion#130, fusionado el 2027-01-02 (rama `private-rooms`, commit del lote 3). Detalle en `bastion2.0/context/revision-salas/05-lote-3-codigo.md`.

---
tipo: decision
id: D-375j
fecha: 2027-01-01
autor: jose
estado: vigente
tema: servidor
---
# D-375j · Si la partida no se guarda los jugadores conservan su lugar
- Jose aprobó la opción A del lote 6 de «Buscar partida» (2027-01-01): los emparejados se apartan, pero no salen de la cola hasta que la partida existe. Si guardarla falla, vuelven a esperar con su tiempo y se intenta hasta diez veces; después los dos leen que no se pudo crear.
- porqué: una falla de segundos en la base les quitaba el lugar a los dos, y CU-09 pide regresarlos a la cola cuando la confirmación falla.
- antes de reintentar, el servidor busca si la partida sí quedó guardada y anuncia esa. Si uno ya estaba en otra partida, solo él sale de la cola. Si uno se desconecta mientras se guarda, la partida lo marca ausente desde el inicio.
- descartado: avisar a la primera y devolver el tiempo al volver a buscar (B); guardar la cola fuera de la memoria, por ejemplo en Redis (C).
- visto en el juego: con el guardado detenido, los dos siguieron en la cola y la partida salió al segundo intento; si el rival se va, el otro conserva su tiempo o ve «perdió la conexión».
- pruebas con base real (LocalDB temporal, ya borrada): 45 de persistencia y 3 de partidas completas pasan; además, cuatro comprobaciones del lote que fallan con el código anterior. Esas cuatro no están en el proyecto.
- lección: entre un grupo de pruebas con base y otro hay que vaciar la instancia; los scripts no cambian la contraseña de un usuario que ya existe y las pruebas fallan con «Login failed».
- límite: si la base no contesta, cada intento espera unos 30 segundos, así que el aviso puede tardar varios minutos.
- dónde vive: el PR Arclyne/bastion#129, fusionado el 2027-01-02 (rama `match-search-keep-place`). Detalle en `bastion2.0/context/revision-buscar-partida/08-lote-6-codigo.md`.

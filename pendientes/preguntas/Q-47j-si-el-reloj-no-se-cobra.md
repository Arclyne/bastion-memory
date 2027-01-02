---
tipo: pregunta
id: Q-47j
fecha: 2027-01-02
autor: jose
estado: contestada por D-410a
grupo: proyecto
---
# Q-47j · Si el reloj no se cobra durante una falla y lo vencido se cierra primero
- **Contestada** (2027-01-02): el tiempo de una falla no se cobra y lo vencido se cierra primero ([[D-410a-el-reloj-no-se-cobra-durante|D-410a]]). El archivo se borra con la [[T-304j-angel-quitar-los-enlaces-a-cuatro|T-304j]].
Qué hay que decidir (con Angel, porque son reglas de la partida que los casos de uso no dicen): Jose ya aprobó las dos. Falta el visto bueno de Angel.
- El tiempo de una falla del servidor no se descuenta del reloj ([[D-398j-el-tiempo-de-una-falla-del|D-398j]]). La otra opción es cobrarlo, como antes.
- Lo que ya había vencido se cierra antes de mover, pedir tablas o abandonar ([[D-397j-antes-de-mover-pedir-tablas-o|D-397j]]). La otra opción es que gane lo que llegue primero al servidor.

Las dos están en el PR Arclyne/bastion#132, fusionado el 2027-01-02, cuya descripción se lo pregunta a Angel.

Recomendación de Claude: aceptar las dos y agregarlas a CU-15, CU-17 y CU-18.

Qué se sabe: `bastion2.0/context/revision-final-partida/02-propuesta.md`.

Bloquea: nada.

---
tipo: pregunta
id: Q-38j
fecha: 2026-12-25
autor: jose
estado: abierta
grupo: proyecto
---
# Q-38j · Huecos 2: cómo frenar al invitado sancionado que vuelve a entrar
Qué hay que decidir: un invitado sancionado puede entrar de nuevo como otro invitado y quedar sin sanción ([[T-183j-huecos-2-que-un-invitado-sancionado|T-183j]]). ¿Se frena, y cómo?
- A. Guardar la sanción por dirección de red durante lo que dure y negar la entrada de invitado desde ahí (frena también a otros en la misma red, como una escuela).
- B. Pedir cuenta registrada después de una sanción: el invitado sancionado ya no puede entrar como invitado desde esa red por un tiempo fijo.
- C. Aceptarlo: el invitado es temporal y solo juega partidas privadas; corregir CU-03 RN-10 y FA-05.

Qué se sabe (segunda revisión de huecos, caso 08, confirmado por Fable leyendo main 42f324ec): `GuestEntryService.cs:50-63` solo revisa el límite por red. CU-03 RN-10 y FA-05 piden conservar la sanción; D-132j (el invitado pierde su cuenta al salir) dejó sin hacer FA-01, FA-05 y FA-06. El primer strike solo silencia el chat.

Ampliación (segunda revisión, caso 45, confirmado por Fable): el mismo hueco afecta a las salas, porque el veto de expulsión y el contador de códigos fallidos van por cuenta y un invitado los evade entrando otra vez; y la sanción casi nunca le llega, porque el strike pide 3 denunciantes distintos sobre una cuenta que se pierde al salir.

Recomendación de Claude (sin aprobar), añadida al cerrar la segunda revisión: C, aceptarlo y corregir CU-03 RN-10 y FA-05. El invitado solo juega partidas privadas y pierde todo al salir; A y B bloquean por dirección de red, y si el juego se usa en la red de la escuela, un bloqueo alcanzaría a todo el salón. Lo de las salas (T-260j) seguiría abierto y habría que decidirlo aparte.

Bloquea: T-183j y T-260j.

---
tipo: decision
id: D-354j
fecha: 2026-12-30
autor: jose
estado: vigente
tema: reglas
---
# D-354j · El filtro de apodos reconoce la palabra aunque la disfracen
- Jose decidió (2026-12-30, «Sí, la combinación»): el filtro separa el apodo en palabras, lee los números como la letra a la que se parecen, no se deja engañar por una letra repetida y busca el término en cada parte, también si está repartido entre varias.
  - Rechaza «SoyTonto», «t0nt0», «t_o_n_t_o» y «AdMin1»; deja pasar «SquadMiner» y «Badminton7».
  - Los términos de menos de cinco letras solo se buscan completos, y hay una lista corta de excepciones.
  - Las sugerencias de apodo pasan por el mismo filtro. Las cuentas que ya existen no cambian.
- porqué: el apodo es público y no se puede cambiar. Se midió con unas 71,000 palabras en inglés y español.
- a sabiendas: se escapa una letra cambiada por otra («tomto»), y puede caer un inocente en minúsculas («squadminer»).
- responde la parte del apodo de [[Q-41j-huecos-2-que-tan-estricto-debe|Q-41j]]; el chat sigue abierto.
- dónde vive: PR Arclyne/bastion#123, fusionado el 2027-01-02. Detalle en `bastion2.0/context/revision-crear-cuenta/07-lote-5-codigo.md`.

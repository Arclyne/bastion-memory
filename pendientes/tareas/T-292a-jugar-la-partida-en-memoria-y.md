---
tipo: tarea
id: T-292a
fecha: 2027-01-02
autor: angel
estado: pendiente
grupo: construir
---
# T-292a · Jugar la partida en memoria y guardarla en la base cada pocos segundos
- idea de Angel (2027-01-02, al revisar el PR Arclyne/bastion#132). Falta acordarla con José; no hay nada programado.
- porqué: hoy cada jugada espera a que la base lea y guarde, y si la base se cae nadie puede mover. En memoria el servidor contesta de inmediato y la partida sigue durante la falla. No se ha medido cuánto se gana.
- diseño:
  - la partida en curso vive en memoria; de ahí se lee y se valida cada jugada.
  - un servicio de fondo guarda juntos los cambios cada pocos segundos (cinco, como ejemplo).
  - el final se guarda en el momento, porque cambia el elo y las estadísticas; si falla, se reintenta como en la [[D-117a-el-cierre-que-falla-se-reintenta|D-117a]].
  - al apagar el servidor, `StopAsync` guarda lo pendiente con varios intentos. .NET da 30 segundos en total por defecto y se puede ampliar.
  - si la base falla, la partida sigue, se reintenta y los jugadores ven un aviso de que su avance podría no guardarse.
- cuidar:
  - la sesión y la cuenta también se leen de la base en cada jugada, así que tienen que estar en memoria.
  - solo puede haber un servidor a la vez, como hoy.
  - un corte de luz, un proceso terminado a la fuerza o una base que no vuelve antes de apagar sí pierden lo que no se guardó.
  - iniciar sesión y registrarse siguen necesitando la base.
- descartado: guardar cada jugada al momento y usar la memoria solo cuando la base falla, porque pierde la mejora de rapidez (Angel).
- hecho cuando: con la base detenida a media partida los dos jugadores siguen moviendo y ven el aviso; al volver la base, la partida queda guardada completa; y apagar el servidor de forma normal no pierde jugadas.
- bloqueada por: unir los PR #120 a #133 y acordarlo con José. Parte de lo que trae el #132 ([[D-398j-el-tiempo-de-una-falla-del|D-398j]]) podría sobrar después.

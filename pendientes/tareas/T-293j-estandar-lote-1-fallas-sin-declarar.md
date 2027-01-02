---
tipo: tarea
id: T-293j
fecha: 2027-01-02
autor: jose
estado: pendiente
grupo: estandar
---
# T-293j · Estándar, lote 1: fallas sin declarar y datos sin revisar
- qué corrige: dos operaciones de la entrada con código mandan `InvalidCredentialsFault` y el contrato no la declara; miembros públicos que no revisan `null`; dos contratos que no documentan `ConcurrentChangeException`; y una revisión fuera del `try` en dos `async void`.
- cambia: juego y servidor. Son 9 faltas de la lista.
- reglas de la v2.8: 7.2.2, 9.4.1, 9.4.2, 9.6.2 y 9.7.1.
- cuidado: declarar la falla no basta. El juego la recibiría como `InvalidCredentialsException`, que `LoginCodeViewModel` no atiende; por eso el lote también cambia esa pantalla.
- ver en el juego: entrar con código, crear una cuenta y verificar el correo.
- código: ya está escrito y probado en una copia. En la computadora de José, `bastion2.0/context/revision-estandar/03-lote-1-codigo.md` lo explica y `parches/lote-01.patch` lo aplica.
- hecho cuando: el lote tiene su commit, pasan las pruebas, se vio en el juego y de [[faltas-al-estandar]] se borraron sus renglones y su fila del plan (lote 1).
- bloqueada por: José lo tiene que aprobar. Va en una rama nueva que sale de `match-return-tests`, la del PR Arclyne/bastion#133.

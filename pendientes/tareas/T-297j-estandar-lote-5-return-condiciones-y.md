---
tipo: tarea
id: T-297j
fecha: 2027-01-02
autor: jose
estado: pendiente
grupo: estandar
---
# T-297j · Estándar, lote 5: return, condiciones y consultas
- qué corrige: cuentas, llamadas y `?:` dentro de un `return`; condiciones que mezclan «y» con «o»; consultas con varias condiciones juntas; `TryGetValue` con objetos; y listas creadas con `new`.
- cambia: juego y servidor. Son 39 faltas de la lista.
- reglas de la v2.8: 3.2.1, 3.4.2, 3.5.1, 5.1.1, 5.3.1 y 9.4.4, y acuerdos del equipo.
- cuidado: cambia tres consultas de `SessionRepository`: se prueban con una base temporal, con el permiso de José.
- ver en el juego: entrar, salir y la misma cuenta en dos equipos.
- código: ya está escrito y probado en una copia. En la computadora de José, `bastion2.0/context/revision-estandar/07-lote-5-codigo.md` lo explica y `parches/lote-05.patch` lo aplica.
- hecho cuando: el lote tiene su commit, pasan las pruebas, se vio en el juego y de [[faltas-al-estandar]] se borraron sus renglones y su fila del plan (lote 5).
- bloqueada por: [[T-296j-estandar-lote-4-guardas-al-inicio|T-296j]].

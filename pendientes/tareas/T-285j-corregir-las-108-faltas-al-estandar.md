---
tipo: tarea
id: T-285j
fecha: 2027-01-02
autor: jose
estado: pendiente
grupo: estandar
---
# T-285j · Corregir las 108 faltas al estándar que siguen en el código
- hecho cuando: cada falta de `src/` en [[faltas-al-estandar]] está corregida o tiene una decisión que la justifica, y su renglón se borró de la nota.
- cómo: en una rama aparte y por lotes, cuando José lo apruebe. Conviene empezar por las siete primeras de la nota; la primera es que el contrato no declara `InvalidCredentialsFault` en `CompleteLogIn` ni en `CompleteLogInWithEmailCode`.
- cuidado: los renglones son de la versión e3416551 de Arclyne/bastion, y 14 de los 151 archivos citados cambiaron después.
- son 132 desde el 2027-01-02, con las de los últimos 13 commits. Los arreglos están escritos y probados fuera del repositorio, en ocho lotes (`bastion2.0/context/revision-estandar`), y esperan que José los apruebe.
- relacionadas: T-15a, T-20a y [[Q-49j-como-se-leen-las-reglas-del|Q-49j]].
- bloqueada por: nada.

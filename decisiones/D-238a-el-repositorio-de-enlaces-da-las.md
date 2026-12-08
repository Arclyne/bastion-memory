---
tipo: decision
id: D-238a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: revision
---
# D-238a · El repositorio de enlaces da las direcciones
- sobre: revisión de clases que solo pasan la llamada (grupo D), `ISocialLinkRepository`
- Angel decidió (2026-12-04): `ISocialLinkRepository.ListByAccount` pasa a `ListUrlsByAccount` y devuelve solo las direcciones, en orden; en EF lee solo la columna `Url`. Se borra `ProfileLinkReader`; los dos servicios de perfil, el fake y `TestProfileEditService` usan el método nuevo.
- porqué: el ayudante leía las entidades completas solo para quedarse con la dirección. Una consulta le toca al repositorio, y ya hay repositorios que devuelven proyecciones (`IMatchRepository` devuelve ids). Nació en 955b77c porque el repositorio siguió el molde genérico de `ListByAccount`.
- Claude eligió (sin aprobar): sin `AsNoTracking` en la consulta, porque una proyección a texto no se rastrea.
- dónde vive: rama `verify-session-directly`, commit 26804b0, fusionado en main con el PR #80 (2026-12-04), encima de D-237a. Compila con 0 avisos y pasan las 2,323 pruebas.

---
tipo: decision
id: D-237a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: revision
---
# D-237a · La cuenta da el id de su foto
- sobre: revisión de clases que solo pasan la llamada (grupo D), `ProfilePhotoPolicy`
- Angel decidió (2026-12-04): `Account.PhotoId` (junto a `HasPhoto`) da el id de la foto o vacío si no hay. Se borra `ProfilePhotoReader`; `ProfileEditService`, `ProfileQueryService` y `TestProfilePhotoService` usan `account.PhotoId`. `TestAccount` suma 2 pruebas (sin foto y con foto).
- porqué: el ayudante solo convertía un dato de la cuenta con una regla del dominio. Lo que se calcula con los datos de una entidad le toca a la entidad, y `Account` ya usaba `ProfilePhotoPolicy` en `ChangePhoto`. Nació en 2ad84a0 junto a los servicios, sin decisión anotada.
- Claude eligió (sin aprobar): `PhotoFileName is null ? string.Empty : ...` en lugar de `HasPhoto ? ... PhotoFileName!`, para no usar el operador `!`.
- dónde vive: rama `verify-session-directly`, commit 3169318, fusionado en main con el PR #80 (2026-12-04), encima de D-236a. Compila con 0 avisos y pasan las 2,323 pruebas.

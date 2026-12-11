---
tipo: decision
id: D-326a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: estandar
---
# D-326a · La foto de perfil se cambia con ChangePhoto
- sobre: [[D-315a-los-nombres-del-codigo-no-dicen|D-315a]], T-108a (grupo 6), CU-07
- Angel decidió (2026-12-10): aplicar el grupo 6 de T-108a.
- porqué: «Upload» dice el transporte; el dominio ya tiene `Account.ChangePhoto`, pareja de `RemovePhoto`.
- Claude eligió (sin aprobar), con Fable como asesor: `UploadPhoto` → `ChangePhoto` en el contrato `IProfileService`, el Host `ProfileService`, la aplicación `IProfilePhotoService`/`ProfilePhotoService` y el cliente `IProfileClient`/`ProfileClient`; `PhotoChange.Upload` → `PhotoChange.NewPhoto` en `ProfilePhotoViewModel`. Pruebas: `FakeProfileClient.UploadedPhotos` → `ChangedPhotos`.
- descartado: `SetPhoto` (no es el verbo del dominio); `ReplacePhoto`/`PhotoChange.Replacement` (falso si no había foto); `PhotoChange.Change` (redundante).
- ojo: también cambia el nombre de la operación en el cable.
- dónde vive: rama `transport-words-domain-names`, [PR 116](https://github.com/Arclyne/bastion/pull/116), fusionado en main 4abe7a8 el 2026-12-10. Pruebas como en [[D-324a-la-cola-de-avisos-de-cada|D-324a]]. No se probó en el juego.

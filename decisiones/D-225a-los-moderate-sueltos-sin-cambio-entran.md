---
tipo: decision
id: D-225a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
---
# D-225a · Los Moderate sueltos sin cambio entran a la línea base
- sobre: D-199a; grupos Moderate de un solo hallazgo del análisis completo de Qodana (main 1ada119): «Property can be made init-only (private)» (2), «Class is never instantiated» (1), «Dictionary lookup can be simplified with 'TryAdd'» (1), «Parameter is only used for precondition check (non-private)» (1), «Type parameter could be declared as covariant» (1) y «Convert static method invocation into extension member call» (1)
- Angel decidió (2026-12-04): ninguno cambia y todos entran a la línea base de Qodana Cloud.
- porqué: `Message.AuthorId` y `RecipientId` son de una entidad de EF (D-199a); EF crea `DeletedRowCount` por reflexión desde `SqlQuery`; con `TryAdd` en `RoomRegistry.TryOpen` la sala podría quedar en un solo diccionario; el parámetro de `ProfileTranslator.ToFault(GuestAccountException)` sirve para que cada `catch` elija su sobrecarga; nadie asigna un `IServiceChannel` a otro de contrato base, así que `out` no sirve; `Enumerable.Reverse(players)` en `FakeTurnOrderShuffler` evita que en C# 14 `.Reverse()` sobre un arreglo lo invierta en su lugar.
- descartado: aplicar cualquiera de los siete; `[UsedImplicitly]` en `DeletedRowCount` (metería una dependencia de JetBrains).
- nota: el hallazgo «Auto-property can be made get-only» de `FakeProfileClient.NextPhotoId` ya no existe, porque la propiedad se borró antes con los miembros privados (D-210a).
- dónde vive: sin cambio de código.

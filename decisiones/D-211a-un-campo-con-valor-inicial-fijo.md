---
tipo: decision
id: D-211a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
---
# D-211a · Un campo con valor inicial fijo se inicializa en su declaración
- sobre: E-17, D-017j, D-178a, E-92; grupo Moderate «Convert constructor into member initializers» del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-04): se aplica E-17 en todo el código, no solo donde avisa Qodana. 60 campos de 39 archivos que recibían en el constructor un valor que no depende de sus parámetros pasan a su declaración (colecciones vacías, `Lock`, `ChatCooldown`, `StackPanel`, `string.Empty`, constantes y valores de enum como `NoticeTone.None`); con D-178a, `new Lock()` queda `new()`. Se borran los 4 constructores de fakes que quedaron vacíos; `Match` conserva su constructor privado vacío porque lo usa EF y sus otros dos constructores ya no encadenan `: this()`.
- Las propiedades siguen recibiendo su valor en el constructor por D-017j (José), así que los 46 avisos de Qodana sobre constructores que solo asignan propiedades (44 en fakes, más `MailSettings` y `ProfilePhotoSettings`) entran a la línea base.
- Claude eligió (sin aprobar): dejar en el constructor los 14 `_uiContext = SynchronizationContext.Current` (lee el hilo en el momento de construir), `SearchChoiceStore._directoryPath` (arma la ruta con `Environment`) y `EmailVerificationViewModel._requestToRetry = Verify` (un método de instancia no puede ir en un inicializador). Los objetos que se crean a partir de constantes se quedan en el constructor (D-213a).
- porqué: con solo leer la declaración se sabe con qué empieza el campo, y el constructor se queda con lo que depende de quien crea el objeto.
- descartado: solo los 13 campos que marca Qodana; mover también las propiedades (va contra D-017j); dejar todo en la línea base.
- código: compila con 0 avisos y pasan las 2,317 pruebas. Sin probar en el juego; las vistas que crean sus `StackPanel` antes del constructor base de Gum (`FriendListView`) son las que más conviene abrir.
- dónde vive: rama `qodana-full-moderate`, sin PR todavía.

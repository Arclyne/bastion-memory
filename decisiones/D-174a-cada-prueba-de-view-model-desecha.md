---
tipo: decision
id: D-174a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-174a · Cada prueba de view model desecha lo que crea
- sobre: D-168a, 9.5.1, E-90
- Angel decidió (2026-12-03): en las clases de prueba, el constructor prepara lo común (equivale a `@BeforeEach` de JUnit, porque xUnit crea una instancia por prueba) y `Dispose` (equivale a `@AfterEach`) desecha directo los view models guardados en campos. La lista de la clase queda solo para los view models extra que una prueba arma en su propio Arrange (por ejemplo la partida de cuatro jugadores). `TestSettingsViewModel` y `TestTwoFactorSettingsViewModel` pasan a implementar `IDisposable`.
- porqué: CA2213 y CA1001 marcaban campos desechables que la clase de prueba no desechaba directo. En dos clases era real (nunca se desechaba el view model); en las otras tres se desechaban por la lista, pero mezclar campos y extras ocultaba quién es dueño de qué. Crear un view model distinto dentro de la prueba es correcto cuando esa prueba necesita un estado propio: moverlo al constructor lo armaría para todas las pruebas y escondería de dónde sale lo que se verifica.
- Claude eligió (sin aprobar): en `TestMainMenuViewModel` la lista se llama `_guestViewModels` (solo guarda los de invitado) y `CreateViewModel` ya no la llena; en `CreateGuestViewModel` el leaderboard de invitado va en su propia variable para no pasar de una línea larga.
- descartado: mover a los constructores los view models que solo usa una prueba; apagar CA2213 o CA1001 en pruebas.
- código: `TestMatchDrawViewModel`, `TestMatchConnectionViewModel`, `TestMainMenuViewModel`, `TestSettingsViewModel`, `TestTwoFactorSettingsViewModel`. Compila sin errores, quedan 2 avisos (IDE0017 en `TestLoginViewModel`) y pasan las 2,317 pruebas.
- dónde vive: rama local `qodana-recommended-profile`, commit 998fea7, PR #69.

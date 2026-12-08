---
tipo: decision
id: D-191a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-191a · Las clases mantienen su constructor explícito
- sobre: 9.4.1, 2.6.1
- Angel decidió (2026-12-04): las clases siguen con constructor explícito y no se usan constructores primarios. `.editorconfig` lleva `resharper_convert_to_primary_constructor_highlighting = none`, con el motivo escrito. Los `record` posicionales siguen como están.
- porqué: Qodana marcó 4 notas «Convert constructor into primary constructor» en el PR #69: `TwoFactorRejectedException`, `AuthenticatorCodeRejectedException` y `ManualTimeProvider` con su temporizador. Hay más de 400 clases con constructor explícito, y casi todas validan sus argumentos con `ThrowIfNull` (1,629 llamadas) antes de guardarlos en campos `readonly` `_camelCase`. El parámetro de un constructor primario no es `readonly`, queda capturado y se usa con nombre de parámetro dentro de la clase.
- descartado: convertir solo esas 4; adoptar constructores primarios en todo el código.
- dónde vive: rama `qodana-remaining-notes`, commit 692366b, PR #73.

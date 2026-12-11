---
tipo: decision
id: D-316a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: construir
---
# D-316a · Ajustes tiene la sección Idioma y guarda el idioma de la cuenta
- Angel decidió (2026-12-10): «haz todos los arreglos» y «Sí, en un segundo PR» ([[T-100a-dejar-cambiar-el-idioma-de-la|T-100a]], B-1): Ajustes tiene dos secciones, Cuenta e Idioma. Idioma cambia el idioma al instante y lo guarda en la cuenta con la operación nueva `IAccountSettingsService.ChangePreferredLanguage` (servicio `PreferredLanguageService`, falla `UnsupportedLanguageFault`). Los invitados también pueden cambiarlo, porque también son cuentas.
- porqué: el inicio de sesión aplica el idioma de la cuenta (D-119a/D-129a), así que sin esta sección una cuenta registrada no podía cambiarlo. Se aplica primero en la pantalla y luego se guarda: si el guardado falla, se muestra un aviso y el idioma se queda en la pantalla. Una sesión vencida cierra la sesión.
- Claude eligió (sin aprobar): `Account.ChangePreferredLanguage` rechaza códigos sin soporte; `MatchSearchViewModel.RefreshChoiceText` rehace el texto «Clásico 9×9 · 3 min», que se arma con `string.Format` y no se vuelve a traducir solo.
- descartado: que el selector del inicio de sesión actualice la cuenta al entrar.
- dónde vive: rama `feature/language-nickname-avatars` sobre main 225cbcd, PR Arclyne/bastion#110 fusionado a main el 2026-12-10 (59e9a42). Revisado en el juego en la nube: es↔en al momento y el servidor registra el cambio.

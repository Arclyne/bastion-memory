---
tipo: decision
id: D-307a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: interfaz
---
# D-307a · Las fechas del cliente usan el idioma elegido y la hora va en 24 h
- Angel decidió (2026-12-10): «haz todos los arreglos» de la prueba completa ([[T-101a-formatear-fechas-y-horas-con-el|T-101a]]): `LanguageService.ApplyLanguage` ya no pone `CultureInfo.CurrentCulture`/`CurrentUICulture`; solo `DefaultThreadCurrentCulture`/`UICulture` y `Strings.Culture`. Los momentos (silencio del chat) se escriben `d MMM yyyy, HH:mm`.
- porqué: poner `CurrentCulture` crea un valor por flujo `async` (`AsyncLocal`): si el cambio pasa dentro de un `await` (el idioma de la cuenta al entrar), al volver del `await` el hilo regresa a la cultura de arranque. Por eso pedro veía «10 Dec 2026» en es-MX. Sin el valor por flujo, todos caen en la cultura por omisión del proceso. El formato `g` de es-MX trae «p. m.» con U+202F, que Nunito no tiene («?»), y además dejaba «p.m..» al final de `ChatMutedUntilFormat`.
- Claude eligió (sin aprobar): el formato 24 h y la prueba `ChangeLanguage_InsideAsyncFlow_FormatsInNewLanguageAfterward` (falla con el código anterior, pasa con el nuevo) y `TestChatTimeText`.
- descartado: pasar la cultura del idioma a cada formateo (decenas de llamadas); cambiar U+202F por un espacio.
- dónde vive: rama `fix/full-playtest-findings` (encima de main 85211ed), commit 9235d7e, PR Arclyne/bastion#109 fusionado a main el 2026-12-10 (225cbcd); compila y pasan las 1,892 pruebas de Client.Tests; revisado en el juego en la nube; historial en es-MX «10 dic 2026», en en-US «10 Dec 2026»; silencio «hasta el 11 dic 2026, 12:37.».

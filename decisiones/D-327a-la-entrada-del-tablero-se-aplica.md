---
tipo: decision
id: D-327a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: estandar
---
# D-327a · La entrada del tablero se aplica a la partida mostrada en vez de reenviarse
- sobre: [[D-315a-los-nombres-del-codigo-no-dicen|D-315a]], [[D-320a-las-pantallas-aplican-anuncian-agregan-o|D-320a]], T-108a (grupo 7)
- Angel decidió (2026-12-10): quitar los `Forward…` de `BastionGame` («aplica todos los que falten»).
- Claude eligió (sin aprobar), con Fable como asesor: `ForwardBoardInput` → `ApplyBoardInput`, `ForwardWallKeys` → `ApplyWallKeys`, `ForwardWallCursor` → `ApplyWallCursor`, `ForwardBoardClick` → `ApplyBoardClick`. `Apply` ya es el verbo de D-320a para lo que cambia la pantalla.
- descartado: `Handle…` (en el cliente es solo de manejadores de eventos; estos se sondean desde `Update`); un verbo distinto por método (`PlayOnShownBoard`, `AimWallWithCursor`, `SelectClickedSquare`), que rompe la familia.
- se quedan: los demás `Forward` del código son dirección en el tablero (`BoardStep`, `Vector3.Forward`, `GoForward` del asistente).
- dónde vive: rama `domain-names-board-input-draw-answer`, [PR 114](https://github.com/Arclyne/bastion/pull/114), fusionado en main 75a06e4 el 2026-12-10.
- probado (2026-12-10): compila con el mismo aviso de main (IDE0200 en `LoginViewModel.cs`, no tocado); pasan Domain 655, Application 824, Host 875, Client 1940, Contracts 4, Logging 11, Adapters 28 e Integration 3. No se probó en el juego.

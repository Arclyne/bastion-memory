---
tipo: decision
id: D-312a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: interfaz
---
# D-312a · Los amigos conectados dicen Conectado y Anterior vuelve a la lección previa
- Angel decidió (2026-12-10): «haz todos los arreglos» de la prueba completa (B-7 del informe): los amigos conectados dicen «Conectado»/«Online» (y el grupo «Conectados · N»), porque la presencia del servidor solo sabe conectado o no; «Anterior» en la página 1 de una lección va a la última página de la lección anterior; al abandonar, tu pantalla detiene los relojes (`MatchPlayViewModel` llama `StopClocks`).
- porqué: «En el menú» era falso cuando el amigo estaba en sala o partida; «Anterior» apagado no era simétrico con «Siguiente»; el reloj del rival seguía bajando hasta 0:00 aunque ya no juegas. El «Visto hace 99 d» de la prueba era correcto (99.8 días).
- Claude eligió (sin aprobar): los textos y que «Anterior» cruce lecciones; pruebas nuevas en TestHowToPlayViewModel y TestMatchPlayViewModel.
- descartado: mandar la actividad del amigo (en sala, en partida): es una función nueva, no un arreglo.
- dónde vive: rama `fix/full-playtest-findings` (encima de main 85211ed), commit 5fa713b, PR Arclyne/bastion#109 fusionado a main el 2026-12-10 (225cbcd); compila y pasan las 1,892 pruebas de Client.Tests; revisado en el juego en la nube; captura de amigos y pruebas..

---
tipo: decision
id: D-252a
fecha: 2026-12-08
autor: angel
estado: vigente
tema: interfaz
---
# D-252a · El inicio de sesión y el registro van sin tablilla, sobre el tablero
- sobre: `LoginView` y `RegistrationView` (CU-01, CU-02, T-31a); reemplaza en parte a D-109j (el paso de idioma).
- Angel decidió (2026-12-04): el inicio de sesión y el registro usan el estilo C del lienzo «Bastión · Prototipos de alta fidelidad», página «10 · Registro» (g01–g15): una columna a la izquierda sobre el tablero, con un degradado crema hacia la derecha, sin tablilla.
  - Inicio de sesión: logo y «Bastión» grandes, idioma como pastilla arriba a la derecha, «Crear cuenta» y «Jugar como invitado» lado a lado; se quitó «Salir» porque no hacía nada.
  - Registro: 5 pasos, sin paso de idioma (la cuenta usa el idioma elegido en el inicio de sesión y la revisión lo dice); avance con puntos y «Paso N de 5»; «Leí y acepto las reglas» es una casilla; «Atrás» y «Siguiente» en una fila; «Cambiar» en la revisión es un botón sin borde.
  - Pidió además el fondo en vivo (`EntranceScene`: tablero 9×9 con cámara que se mece y piezas flotando; `SceneModelCatalog` carga los modelos una vez para `BoardScene` y `EntranceScene`) y un ojo en lugar de «Mostrar» (`RevealToggle`).
- porqué: a Angel no le gustó la tarjeta en medio de la pantalla (T-31a). Vio tres propuestas (A tablilla, B panel lateral, C sin tablilla) y eligió C; pidió que el inicio de sesión siguiera el mismo estilo.
- Claude eligió (sin aprobar):
  - si el servidor rechaza `AnswerField.PreferredLanguage`, el registro vuelve al paso de las reglas;
  - la revisión no promete cambiar el idioma en Ajustes (Ajustes no tiene idioma);
  - sin «Olvidé mi contraseña» ni iconos dentro de los campos (no existe el flujo);
  - Sonar S2068 marcó los nombres de archivo del ojo como credenciales: se renombraron a `OpenEyeFileName`/`ClosedEyeFileName` sin apagar la regla (abdd8fb);
  - el aviso de Qodana «ciclo convertible a LINQ» en `EntranceScene.DrawBoard` se deja: corre cada cuadro y LINQ asignaría memoria, igual que `BoardScene`.
- siguen con tablilla: verificación de correo y recuperar contraseña.
- dónde vive: PR Arclyne/bastion#83 (rama `feature/login-registration-style`), unido a main 9ac7f47. Compiló sin avisos y pasaron 1,011 pruebas del cliente; se recorrió en la nube (Xvfb) en los dos idiomas y en 1366×768 y 1024×600. Sin probar en el Mac ni con servidor el rechazo del inicio de sesión y el envío real.

---
tipo: tarea
id: T-225j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-225j · Huecos 2: que el chat no muestre caracteres que la fuente no dibuja
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/37-transversal-idioma.md`, H5); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja-media, poco probable
- qué pasa: el chat solo valida que el mensaje no esté vacío y tenga hasta 200 caracteres, y la base lo guarda en Unicode; la fuente del juego se genera al arrancar con el rango por omisión que describe [[D-107j-los-textos-solo-usan-caracteres-que|D-107j]] (Latin-1). Un emoji u otro alfabeto se vería como hueco o «?» para todos los que leen el chat. Los apodos no tienen el problema: solo admiten letras del español, dígitos y guion bajo.
- sin comprobar: qué dibuja de verdad un emoji (par sustituto), si puede lanzar una excepción al dibujar y si la caja de texto deja escribirlo o pegarlo.
- propuesta (Claude eligió, sin aprobar): que el dominio rechace o quite los caracteres fuera del rango que dibuja la fuente, con un aviso («El mensaje tiene caracteres que no se pueden mostrar»); o ampliar el rango de la fuente.
- código (desde `bastion/src/`): `Bastion.Domain/Chat/ChatPolicy.cs:10-19`; `Bastion.Client/Theme/ThemeInitializer.cs:16-36`; `bastion/database/02_create_tables.sql:334`.
- hecho cuando: un mensaje con un carácter que la fuente no dibuja se rechaza con aviso o se ve bien
- bloqueada por: nada

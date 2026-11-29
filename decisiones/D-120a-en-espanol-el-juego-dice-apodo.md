---
tipo: decision
id: D-120a
fecha: 2026-11-29
autor: angel
estado: reemplazada por D-122a
tema: interfaz
---
# D-120a · En español el juego dice apodo y en inglés nickname
- Angel decidió (2026-11-29): los textos en español del juego dicen «apodo» y los textos en inglés dicen «nickname». Resuelve la pregunta de José sobre «apodo» o «nickname», que se borró.
- porqué: es parte de la internacionalización: cada idioma usa su palabra. El inicio de sesión y la búsqueda de amigos decían «nickname» en español y el registro decía «apodo».
- Claude eligió (sin aprobar): solo se cambiaron los `<value>` de `Strings.es-MX.resx`: siete textos del inicio de sesión y de la búsqueda de amigos. Los nombres de las claves (`RegistrationNickname…`) y del código siguen en inglés, por E-01. `LoginCredentialsRejected` decía «usuario» y «username»: ahora dice «Tu apodo o correo no coincide con la contraseña» y «Your nickname or email doesn't match the password».
- descartado: usar «nickname» también en español.
- requisitos: Angel pidió igualarlos (2026-11-29). La prosa de requisitos-bastion dice «apodo» (rama `apodo-en-espanol`, commit 4bbb131, sin subir). El atributo `nickname` del modelo de datos no cambia, porque es un identificador.
- dónde vive: `Strings.es-MX.resx`, en la rama `account-settings` sin commit. No se ha abierto el juego para verlo.

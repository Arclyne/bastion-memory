---
tipo: decision
id: D-122a
fecha: 2026-11-29
autor: angel
estado: vigente
tema: interfaz
---
# D-122a · En español el juego dice nombre de usuario y en inglés username
- Angel decidió (2026-11-29): seguir la convención de otros juegos. En español, siempre «nombre de usuario», nunca «usuario» solo, que nombra a la persona y no a su nombre («Nombre de usuario o correo», «Sin tu nombre de usuario»). En inglés, «username». Reemplaza a D-120a.
- porqué: «nombre de usuario» es lo que usan la mayoría de los juegos en español (Roblox, Chess.com) para el nombre con el que se entra; en Bastión ese mismo nombre es también el que ven los demás.
- Claude eligió (sin aprobar): solo cambiaron los `<value>` de `Strings.resx` y `Strings.es-MX.resx`; las claves y el código siguen diciendo `Nickname`, y el atributo `nickname` del modelo de datos tampoco cambia, porque son identificadores (E-01). «Nombre de usuario» es más largo que «Apodo»: no se abrió el juego para ver si cabe en sus campos, sobre todo «Nombre de usuario o código de amigo» en la búsqueda de amigos.
- descartado: «apodo» (D-120a) y «nickname» en español.
- requisitos: la prosa en español de requisitos-bastion dice «nombre de usuario» (PR Arclyne/requisitos-bastion#10, sin fusionar; falta compilar el PDF).
- dónde vive: PR Arclyne/bastion#47, fusionado en main 528bd3f (2026-11-30).

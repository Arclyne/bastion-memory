---
tipo: decision
id: D-339j
fecha: 2026-12-24
autor: jose
estado: vigente
tema: construir
---
# D-339j · El código por correo no agrega pruebas de persistencia
- Jose decidió (2026-12-24, «Acepto lo recomendado» sobre `bastion2.0/context/revision-codigo-correo/revision-propuesta-2026-12-24.md`, decisión nueva 4, opción A): el código por correo no agrega pruebas de persistencia. Los valores nuevos (`EMAIL_CODE` y los ocho resultados) se comprueban en la prueba en el juego, con una consulta a `AccessLog` al final.
- porqué: hoy ninguna prueba de persistencia cubre `VerificationCodeRepository`; esas pruebas usan Testcontainers ([[D-303a-la-partida-punta-a-punta-se|D-303a]]) y esta computadora no tiene Docker; GitHub solo corre Qodana.
- descartado: instalar Docker Desktop (WSL2, administrador y reinicio); escribirlas para que Angel las corra; un flujo de GitHub que corra las pruebas.
- dónde vive: sin código ([[T-100j-usar-y-quitar-el-segundo-factor|T-100j]]).

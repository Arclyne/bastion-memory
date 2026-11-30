---
tipo: decision
id: D-124a
fecha: 2026-11-29
autor: angel
estado: vigente
tema: datos
---
# D-124a · El icono y los enlaces del perfil se guardan en Account y SocialLink
- Angel decidió (2026-11-29): empezar el perfil guardando en la base el icono y los enlaces a redes, con Fable 5.2 como asesor de Claude.
- porqué: CU-07 RN-02, RN-03 y RN-06, y CU-08, los leen; la base no los tenía.
- Claude eligió (sin aprobar), con la revisión del asesor:
  - `Account.IconId TINYINT` con DEFAULT 1 y CHECK 1–32; el dominio también nace con el primer icono, porque EF manda el valor y el DEFAULT no aplicaría;
  - tabla `SocialLink` con llave sustituta, `UNIQUE (AccountId, Position)` y CHECK 1–4, igual que `EnlaceRed` del capítulo de datos, con los nombres en inglés;
  - entidad y repositorio propios (`SocialLink`, `ISocialLinkRepository` en `IUnitOfWork`), sin navegación desde `Account` y sin colección owned;
  - borrar los enlaces con el procedimiento `usp_SocialLink_DeleteByAccount`, porque el usuario de conexión no tiene DELETE (`01_create_database.sql`);
  - sin `ON DELETE CASCADE`: la fila de `Account` nunca se borra (REQ D-07, REQ D-17);
  - los dos enlaces de muestra de `luis_quo` van en el mismo script 12;
  - límites en `ProfilePolicy` (primer y último icono, 4 enlaces, 500 caracteres).
- dónde vive: rama `profile` (de main 528bd3f), PR Arclyne/bastion#48 (955b77c, abierto); script `database/12_add_profile_icon_and_links.sql`. Compila y pasaron las 1,706 pruebas (2026-11-29). El script quedó aplicado en `bastion-sql` a las 20:38 con `sqlcmd` dentro del contenedor (comprobado: existen `Account.IconId` y `SocialLink`); antes de eso el inicio de sesión fallaba con «Invalid column name 'IconId'».

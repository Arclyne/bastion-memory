---
tipo: referencia
verificado: 2026-11-13 (decisiones.tex de requisitos-bastion@214f749; tablas de database/*.sql en Arclyne/bastion@6dfb198 leídas por script; los scripts no se ejecutaron)
---
# Modelo de datos

No se copia el modelo. Fuentes:
- análisis y diagramas: `requisitos-bastion` (`modelo/`, `er/`, `bd/`, `modelo-datos.tex`, `implementacion/`), con nombres en español;
- lo que existe: `database/01_create_database.sql` a `07_create_private_messages.sql` en el repositorio de código, con nombres en inglés (E-01). Tablas, columnas y procedimientos: sección «base de datos» de [[mapa-codigo]].

## Decisiones de los requisitos que fijan el modelo
REQ D-02 (el invitado es un Usuario), REQ D-03 (seis ranuras de cosméticos; fuera del alcance por D-003a), REQ D-04 (estadísticas por modo, 1:N), REQ D-05 (Sancion con ámbito en lugar de Baneo), REQ D-07 y REQ D-17 (borrado lógico y anonimización), REQ D-09 (catálogos precargados), REQ D-11 (una participación sin terminar por jugador), REQ D-22 (núcleo y fase posterior en dos scripts), REQ D-23 (un solo CodigoVerificacion), REQ D-24 y REQ D-27 (cola, plazas y expulsados en memoria).

## Reglas del equipo
- EF Core se ajusta a los scripts, sin migraciones (SAD ADR-005).
- Entidades de EF: R-01, R-19, R-20, R-31. Consultas: R-32, R-33. Largo de columnas desde una sola definición: E-47.

## Diferencias conocidas
- `database/16_remove_out_of_scope.sql` (main a29e21b) quita Mute, Block, Appeal, sus procedimientos, `usp_Room_Close` y las columnas sin uso (D-139a, D-140a). `02` y `03` no se editan, así que sus comentarios `@entity` aún describen lo quitado. `ModerationLog` se queda para CU-27. Sin probar contra una base (T-55a).
- `database/17_track_ended_sanctions.sql` (main a295e34, PR Arclyne/bastion#59) redefine la columna calculada `Sanction.IsActive` con `RevokedAt` y `EndedAt` y agrega `SUSPENSION_LIFTED` a `CK_ModerationLog_Action` (D-154a). Sin correr contra una base (T-67a).
- `database/18_remove_unused_close_reasons.sql` (rama `qodana-full-moderate`) borra las filas de prueba con `REMOTE_LOGOUT`, `ACCOUNT_DELETED` y `PASSWORD_RESET` y rehace `CK_Session_CloseReason` y `CK_VerificationCode_Purpose` sin ellos (D-207a). Sin correr contra una base (T-83a).
- Comentarios de los scripts contra E-67 (Q-03a).
- Sin comprobar: que cada tabla del núcleo de `bd/crear_tablas.sql` de los requisitos tenga su equivalente en `database/`.

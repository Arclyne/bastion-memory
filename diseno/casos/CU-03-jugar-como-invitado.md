---
tipo: caso
id: CU-03
nombre: Jugar como invitado
prioridad: Must
categoria: Obligatorio
estado: parcial
decisiones: REQ D-02, D-131j, D-132j, D-133j, D-134j, D-135j, D-136j, D-137j, D-155a, D-355j, D-356j, D-357j
verificado: 2026-11-30 (Claude de Angel: nombres de tipos y operaciones en Arclyne/bastion@cfc35ae, que compila y pasa las pruebas; el caso no se leyó completo. La prueba en vivo y el script 14 en la base son de José, T-48j); 2026-12-30 (Claude de José: el caso completo contra la rama del PR #124, compilada, con sus pruebas sin Docker y probada en el juego; main sigue sin esos cambios)
---
# CU-03 · Jugar como invitado
Fuente: `requisitos-bastion/casos/CU-03-jugar-como-invitado.tex` (no se copia).

## Código
- `IAccountService.EnterAsGuest`
- `GuestEntryService`
- `GuestPolicy`
- `AccountRepository`
- `AccessLogRepository`
- `SessionVerifier`
- `LoginViewModel`
- `MainMenuView`
- `PlayerNameConverter`

En main por el PR Arclyne/bastion#51 (cfc35ae). La base guarda el número del invitado desde el script 14 (D-137j).

## Nota
Parcial a propósito: el invitado solo se une a salas por código (D-131j), que acota CU-03 RN-05. Falta corregir los requisitos (T-52j) y lo pendiente está en T-47j, T-49j a T-52j y T-54j. Angel aceptó D-131j por encima de D-126a y D-127a (D-155a).

Revisión completa de diciembre (Claude de José, 2026-12-30): siete lotes en el PR Arclyne/bastion#124, **abierto y sin fusionar**, que sale del #123. Cambia los avisos y el menú del invitado (D-356j), quién hereda la sala (D-355j), el límite de entradas (D-357j) y deja de mandarle el chat general. No trae scripts. Queda por decidir si las cuentas viejas caducan (Q-45j). Documentos en `bastion2.0/context/revision-invitado/`.

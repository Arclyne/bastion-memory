---
tipo: tarea
id: T-46a
fecha: 2026-11-30
autor: angel
estado: pendiente
grupo: interfaz
---
# T-46a · Mostrar el icono o la foto en el resto de pantallas
- hecho cuando: Ajustes › Cuenta, los asientos de sala, la lista de amigos, el historial y la pantalla de partida muestran el icono o la foto de cada jugador (`AvatarView`), no un círculo vacío. Hoy los muestran la tarjeta propia, editar perfil (D-130a), el chip del menú y el ranking (D-245a).
- bloqueada por: nada; los contratos de esas pantallas tendrían que traer `IconId` y `PhotoId`, que ya trae `PlayerIdentity` en el servidor, y la foto se lee con `ProfilePhotoCache` (D-245a).

---
tipo: tarea
id: T-63a
fecha: 2026-11-30
autor: angel
estado: pendiente
grupo: probar
---
# T-63a · Probar en el juego los avisos de sanción
- hecho cuando:
  - con el strike 1, el chat global, el privado y el de partida del sancionado se bloquean al instante y muestran hasta cuándo;
  - con el strike 2, el sancionado que está en una sala vuelve al inicio de sesión con «Tu cuenta fue suspendida» y la fecha, y los demás ven que salió (o que se cerró la sala si era anfitrión);
  - con el strike 2 o 3 en medio de una partida, el rival recibe la victoria por abandono y el sancionado vuelve al inicio de sesión;
  - con el strike 3, el aviso dice «Tu cuenta fue bloqueada»;
  - un cliente sancionado que perdió la conexión deja de mostrar «Reconectando...» y vuelve al inicio de sesión con «Tu sesión terminó».
- bloqueada por: fusionar el PR Arclyne/bastion#57 (D-151a).

---
tipo: tarea
id: T-259j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-259j · Huecos 2: casos menores al cerrar la ventana
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/38-transversal-cerrar-ventana.md`, H2, H3 y H5); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- cerrar la ventana no cierra la sesión: queda abierta hasta 24 h sin uso (el token vivía en memoria); CU-01 RN-17 solo prevé el cierre voluntario o el vencimiento. Con la red muerta, el cierre espera hasta 5 s sin decir nada. La búsqueda y la sala sí se limpian cuando el servidor nota la caída del canal (`Bastion.Client/BastionGame.cs:115-144`; `Bastion.Client.Networking/ServerConnection.cs:130-149`; `Channels/ChannelLifecycle.cs:13, 93-115`; `Bastion.Domain/Sessions/Session.cs:7, 18, 54-57`).
- nota: en el versus, confirmar el cierre suma al contador de abandonos y matar el proceso no; [[D-285j-salir-a-proposito-se-castiga-y|D-285j]] ya lo dice, queda como atajo conocido.
- documento: CU-01 RN-15 dice que el token del invitado se guarda en el equipo, contra [[D-132j-el-invitado-no-se-recupera-al|D-132j]]; el texto del juego ya es correcto.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada

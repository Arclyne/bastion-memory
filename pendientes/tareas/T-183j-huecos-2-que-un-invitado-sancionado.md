---
tipo: tarea
id: T-183j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-183j · Huecos 2: que un invitado sancionado no vuelva como otro invitado
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/08-partida-invitado.md`, H2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, poco probable
- qué pasa: entrar como invitado solo revisa el límite por red (`GuestPolicy`: 5 entradas por hora por dirección), nunca una sanción previa. El invitado sancionado va al inicio de sesión y «Jugar como invitado» le da al momento una cuenta nueva sin strikes. El primer strike solo silencia el chat; la suspensión llega con el segundo, así que para quitarse el silencio basta salir y volver a entrar.
- qué pide el caso de uso: CU-03 RN-10 y FA-05 (conservar la sanción mientras dure). Viene de D-132j (el invitado pierde su cuenta al salir), que no hizo FA-01, FA-05 ni FA-06.
- propuesta: depende de [[Q-38j-huecos-2-como-frenar-al-invitado|Q-38j]].
- código (desde `bastion/src/`): `Bastion.Server.Application/Accounts/Guests/GuestEntryService.cs:50-79`; `Bastion.Domain/Accounts/GuestPolicy.cs:10, 13`; `Bastion.Client/Screens/Navigator.cs:346-357`; `Bastion.Domain/Moderation/ReportPolicy.cs:56`; `StrikePolicy.cs:24`.
- relacionado: [[T-119j-huecos-aclarar-los-mensajes-menores-de|T-119j]] (solo el texto), [[T-52j-corregir-cu-03-en-los-requisitos|T-52j]].
- otro caso (segunda revisión, caso 25, confirmado por Fable, media): una cuenta registrada suspendida también puede pulsar «Jugar como invitado» y entrar al momento sin sanción; el aviso de la sanción se borra al pulsarlo (`LoginViewModel.cs:230-239`; `GuestEntryService.cs:50-63`). La misma decisión ([[Q-38j-huecos-2-como-frenar-al-invitado|Q-38j]]) debe cubrir los dos casos.
- más (segunda revisión, caso 45, confirmado por Fable, media, común): la sanción casi nunca llega a un invitado, porque el strike pide 3 denunciantes registrados distintos sobre la misma cuenta, en una sala de 2 solo hay uno posible y la cuenta se pierde al salir; CU-27 RN-07 y CU-03 RN-10 quedan sin efecto práctico (`ReportPolicy.cs:11, 48-57`; `PlayerReportService.cs:42, 167-168`).
- hecho cuando: un invitado sancionado no puede quitarse la sanción entrando de nuevo, o el equipo decide aceptarlo y corrige CU-03
- bloqueada por: Q-38j

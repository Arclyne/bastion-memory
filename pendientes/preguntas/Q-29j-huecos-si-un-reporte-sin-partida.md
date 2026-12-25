---
tipo: pregunta
id: Q-29j
fecha: 2026-12-24
autor: jose
estado: abierta
grupo: proyecto
---
# Q-29j · Huecos: si un reporte sin partida ni sala cuenta para el strike
- qué hay que decidir: tres cuentas de acuerdo pueden banear a cualquiera en 48 h con reportes desde el perfil, sin haber jugado con él. Opción A: solo cuentan para el strike los reportes con partida o sala compartida. Opción B: mantener la regla y dar alguna salida al sancionado. Opción C: aceptar el riesgo y anotarlo.
- qué se sabe: la regla está escrita en CU-27, pero el abuso no aparece como riesgo aceptado. `Bastion.Server.Application/Moderation/PlayerReportService.cs:100-122`; `Bastion.Domain/Moderation/ReportPolicy.cs:14, 48-57`; D-151a.
- bloquea: [[T-162j-huecos-impedir-que-tres-cuentas-baneen|T-162j]].

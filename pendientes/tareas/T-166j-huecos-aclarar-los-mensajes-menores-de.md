---
tipo: tarea
id: T-166j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-166j · Huecos: aclarar los mensajes menores de ranking y reportes
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 9); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- «No se pudo guardar el reporte. Inténtalo otra vez.» cuando el reporte y la sanción ya se guardaron: falla la base al cerrar la sala del sancionado, y tampoco salen la salida de la partida ni el aviso (`Bastion.Server.Host/Reports/ReportService.cs:76-79, 116-130`).
- el filtro del historial usa cómo terminó la partida y la fila muestra cómo terminó el jugador (solo difiere en cuatro); no hay filtro de desconexión.
- «Este jugador ya no se puede reportar.» cuando solo salió de la sala; sí se puede desde su perfil.
- al silenciado no se le dice por qué: «Varios jugadores te reportaron. Podrás volver a escribir el {fecha}.»
- las reglas que se aceptan al registrarse hablan de moderadores que no existen: «Si varios jugadores reportan una cuenta, el juego la silencia, la suspende o la cierra.»
- el invitado no ve «Reportar» y nada le dice que necesita una cuenta.
- reporte repetido sin pruebas: «Ya reportaste a {jugador} hoy. Podrás reportarlo de nuevo mañana, o desde una partida o sala que compartan.»
- «Estamos reconectando...» en el ranking cuando solo falló esa carga; al sancionado en plena partida se le dice «Abandonaste la partida.» y su historial dice «Abandono».
- textos propuestos: Claude eligió, sin aprobar. Relacionado: T-28j (sesión vencida al reportar), T-21j.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada

---
tipo: decision
id: D-126a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: interfaz
---
# D-126a · La tarjeta propia de CU-08 se abre desde el chip de identidad del menú
- Angel decidió (2026-11-29): hacer la tarjeta propia de CU-08 (FA-02) siguiendo el estándar, con Fable como asesor; la tarjeta de otro jugador esperaba a decidir su marcador (D-138a).
- porqué: después de editar el perfil (CU-07, D-125a) el jugador no podía ver cómo lo ven los demás.
- Claude eligió (sin aprobar):
  - una sola operación `IProfileService.GetProfile(sessionToken, nickname)` que sirve para la tarjeta propia y para la de otro jugador; busca por nombre de usuario aunque CU-08 dice id_usuario, porque el cliente no conoce los AccountId; el servidor decide si es la propia comparando cuentas (`PlayerRelationship.Self`);
  - los invitados pueden ver tarjetas; la tarjeta de un invitado no trae enlaces ni estadísticas;
  - una cuenta que no está activa (pendiente, suspendida, baneada o borrada) o un nombre que no existe se rechaza con `PlayerNotFound`;
  - un registro por cada modo activo, con elo, partidas, ganadas y perdidas; si nunca jugó ese modo se muestra el elo inicial y «Aún sin partidas»; el porcentaje de victorias se calcula en el cliente y se redondea;
  - la presencia («En el menú») no va en el contrato todavía;
  - la tarjeta se abre al hacer clic en el chip de identidad de la esquina; «Editar perfil» abre la misma pantalla de CU-07 encima y, al guardar, la tarjeta se recarga; Escape cierra primero la pantalla de editar y luego la tarjeta;
  - «Historial» no se mostraba hasta CU-26 (ya está, D-127a); los enlaces se muestran por su dominio sin «www.» y todavía no se abren (T-39a);
  - los enlaces van en su propia fila bajo el nombre, no junto a él como en el prototipo, para que cuatro dominios largos quepan;
  - el cuadro «Así te ven los demás» es de borde continuo (Gum no dibuja bordes punteados).
- descartado: mover las clases de editar perfil a `Screens/MainMenu/Profile/` como sugirió Fable; se dejaron en `Settings/` para no tocar más archivos.
- dónde vive: rama `profile`, PR Arclyne/bastion#48 (955b77c, abierto). Servidor: `ProfileQueryService`, `IAccountRepository.FindByNickname`, `IModeStatisticRepository.ListByAccount`, `IGameModeRepository.ListActiveGameModes`, `FriendRelationshipResolver.Load`. Cliente: `Screens/MainMenu/Profile/` (`PlayerCardViewModel`, `PlayerCardView`, `ModeTileViewModel`, `LinkChipViewModel`). Compila y pasan las 1,745 pruebas; Angel abrió el juego y la tarjeta funciona (2026-11-29). Al correr las pruebas salieron dos fallas que se corrigieron: «…» no está en la fuente (se cambió por «...», también en «Guardando...» de CU-07) y la pantalla de editar no marcaba el icono guardado al abrirse porque la carga contaba como «ocupada» (`ProfileEditViewModel.ShowSelectedIcon`).
- acotada por D-155a (2026-11-30): los invitados ya no ven tarjetas de otros jugadores (D-131j); lo demás sigue vigente.

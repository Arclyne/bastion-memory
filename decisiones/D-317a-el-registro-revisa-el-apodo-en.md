---
tipo: decision
id: D-317a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: construir
---
# D-317a · El registro revisa el apodo en su paso con el servidor
- Angel decidió (2026-12-10): «haz todos los arreglos» y «Sí, en un segundo PR» ([[T-106a-revisar-el-apodo-del-registro-en|T-106a]], B-8): el paso 2 del registro pregunta al servidor con `IRegistrationService.CheckNickname` antes de avanzar. Si el apodo está ocupado, muestra el aviso y 3 sugerencias; si tiene un término prohibido, lo borra y avisa; si no es válido, lo rechaza ahí mismo.
- porqué: antes el rechazo llegaba hasta «Crear cuenta» y regresaba al paso 2. La consulta no guarda ni registra nada. No abre una forma nueva de averiguar apodos, porque `Register` ya responde `NicknameInUse` a quien no ha iniciado sesión. No se agregó límite de intentos: queda como pendiente si hiciera falta.
- Claude eligió (sin aprobar): si el servidor no responde, el paso avanza igual, porque `Register` vuelve a revisar al final; `GoForward` ignora clics mientras está ocupado.
- descartado: revisar solo al final (como estaba). La lista de groserías del chat («idiotas») queda fuera de esta decisión.
- dónde vive: rama `feature/language-nickname-avatars` sobre main 225cbcd, PR Arclyne/bastion#110 fusionado a main el 2026-12-10 (59e9a42). Revisado en el juego en la nube con «pedro_peon»: aviso de ocupado y sugerencias pedro_peon1..3.

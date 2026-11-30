---
tipo: decision
id: D-129a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: interfaz
---
# D-129a · El idioma preferido se cambia solo en Ajustes, no en editar perfil
- Angel decidió (2026-11-29): el idioma preferido no va en la pantalla de editar perfil; se cambia solo en Ajustes › Idioma (D-119a). Aprueba lo que Claude había elegido en D-123a.
- porqué: CU-07 pide el selector de idioma en `GUI_EditProfile` (pasos 1, 8, 10 y 14, FA-05, POST-01), pero Ajustes ya guarda ese mismo dato en la cuenta.
- Claude eligió (sin aprobar): nada.
- descartado: agregar el idioma a `SaveProfile` y construir FA-05.
- dónde vive: código sin cambios (`ProfileEditViewModel`, `SettingsViewModel`). Falta corregir CU-07 en requisitos-bastion (T-43a).

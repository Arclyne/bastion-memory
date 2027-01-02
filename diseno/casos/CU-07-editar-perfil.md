---
tipo: caso
id: CU-07
nombre: Editar el perfil y las preferencias
prioridad: Must
categoria: Obligatorio
estado: parcial
decisiones: D-118a, D-119a, D-123a, D-124a, D-125a, D-129a, D-130a, D-230a, D-363j, D-364j, D-365j, D-366j
verificado: 2026-11-30 (Claude de Angel: nombres de tipos en Arclyne/bastion@cfc35ae, que compila y pasa las pruebas; el caso no se leyó completo ni se abrió el juego); 2026-12-10 (Claude de José: solo el idioma de la cuenta, en main 59e9a42 que compila sin avisos; no se abrió el juego); 2026-12-31 (Claude de José: rama del PR Arclyne/bastion#127, compilada, con sus pruebas y probada en el juego; main sigue sin esos cambios)
---
# CU-07 · Editar el perfil y las preferencias
Fuente: `requisitos-bastion/casos/CU-07-editar-perfil.tex` (no se copia).

Prototipo: canvas de alta fidelidad, página «04 · Perfil», tarjetas p02 (completa), p05 (estados), p06 (avisos), p09 (flujo), p17, p19 y p20 (idioma y tamaños) (D-123a). La base guarda el icono y los enlaces desde el script 12 (D-124a).

## Código
- `IProfileService.GetEditableProfile`
- `IProfileService.SaveProfile`
- `ProfileEditService`
- `ProfilePolicy`
- `SocialLink`
- `ProfileClient`
- `ProfileEditViewModel`
- `ProfileEditDialogView`
- `IProfileService.ChangePhoto` (D-326a)
- `ProfilePhotoService`
- `ProfilePhotoViewModel`
- `IAccountSettingsService.ChangePreferredLanguage`
- `PreferredLanguageService`
- `LanguageSettingsViewModel`

En main por el PR Arclyne/bastion#48 (955b77c). Angel probó la pantalla en el juego (2026-11-29); pasan las 1,745 pruebas.

El idioma se cambia solo en Ajustes (D-129a). Los dibujos de los iconos y la foto propia (D-130a) están en main por el PR Arclyne/bastion#50 (189bf86) y pasan las pruebas, pero nadie ha abierto el juego con la foto ni corrido el script 13 en la base. Por eso sigue parcial.

Desde el PR Arclyne/bastion#110 (main 59e9a42, 2026-12-10) el idioma elegido en Ajustes también se guarda en la cuenta con `IAccountSettingsService.ChangePreferredLanguage`, para que el juego abra en ese idioma en cualquier computadora; los invitados también pueden cambiarlo, y un código que el juego no ofrece da `UnsupportedLanguageFault`. Compila y tiene pruebas; nadie lo ha probado en el juego.

Los enlaces solo aceptan redes de una lista (D-230a, reemplaza la lista de acortadores de D-125a); está en un parche sin aplicar en main.

Revisión de diciembre, PR Arclyne/bastion#127, fusionado el 2027-01-02: no se puede guardar un perfil que no cargó, el aviso dice qué se guardó (D-363j), el servidor vuelve a escribir la foto (D-364j), los enlaces se completan solos (D-365j), gana el último equipo que guarda (D-366j) y el idioma se puede reintentar. La foto ya se probó en el juego.

---
tipo: tarea
id: T-100a
fecha: 2026-12-10
autor: angel
estado: pendiente
grupo: ahora
---
# T-100a · Dejar cambiar el idioma de la cuenta
- qué: B-1. El selector de idioma del inicio de sesión se ignora: `LoginViewModel.EnterMainMenu` aplica `session.PreferredLanguage` de la cuenta. Ajustes no tiene la sección Idioma de D-119a/D-129a, así que una cuenta registrada no puede cambiar de idioma.
- arreglo propuesto (Claude eligió, sin aprobar): construir Ajustes › Idioma, que guarde `PreferredLanguage` en el servidor; otra opción: que el selector del inicio de sesión actualice la cuenta al entrar.
- de dónde: Informe: carpeta del proyecto `prueba-completa-2026-12-10/informe.md` (prueba en la nube de main 85211ed, 2026-12-10).
- hecho cuando: la persona cambia el idioma y al volver a entrar se conserva.
- bloqueada por: nada.

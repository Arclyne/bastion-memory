---
tipo: referencia
verificado: 2026-11-29 (carpetas de Bastion.Client en Arclyne/bastion@6dfb198; índice del canvas de alta fidelidad leído, páginas sin revisar una por una salvo a02 y a03; el juego no se abrió); 2026-12-08 (Claude de Angel: carpetas de `Screens` en main d5ef255 tras los PR #79 a #86; no se abrió el juego); 2026-12-21 (Claude de Angel: fondo del menú en la rama del PR #119, visto en el juego)
---
# Interfaz

## Fuentes
- Prototipos: el canvas «Bastión · Prototipos de alta fidelidad» (https://claude.ai/artifact/JMdfC1XAcc8CrT2UE7M5AR), con una página por zona del juego (D-118a). Los bocetos de `requisitos-bastion/Prototipos/` están obsoletos.
- Estilo: 3D low-poly, peones básicos (D-001a). Modelos en Blender (D-002a). Sin skins (D-003a).

## Qué pantallas existen en el código
| Carpeta de `Bastion.Client/Screens` | Qué hay |
|---|---|
| `Login` | inicio de sesión sin tablilla sobre el tablero en vivo (`EntranceScene`), idioma como pastilla arriba a la derecha (D-252a) |
| `Registration` | registro de 5 pasos con el mismo estilo, avance con puntos (`StepDots`) y casilla de reglas (`CheckField`); verificación de correo aún con tablilla (D-252a) |
| `MainMenu` | menú sobre el tablero 3D quieto (D-332a), chip propio con icono o foto (D-245a), botones de icono con nombre al pasar el cursor para ranking, chat, amigos y ajustes (D-330a), búsqueda clasificatoria y diálogo de presencia |
| `MainMenu/Chat` | chat de lobby y conversaciones privadas, con reporte desde el mensaje |
| `MainMenu/Friends` | amigos, solicitudes, código de amigo |
| `MainMenu/Leaderboard` | ranking global y de amigos con icono o foto en cada fila (D-245a); sin «Buscar partida» (D-243a) |
| `MainMenu/Profile` | perfil propio y tarjeta de otro jugador, enlaces que abren el navegador (D-230a) |
| `MainMenu/History` | historial de partidas |
| `MainMenu/Rooms` | salas privadas |
| `MainMenu/Settings` y `MainMenu/Security` | ajustes, contraseña y segundo factor |
| `Reports` | reportar a un jugador |
| `Matches` y `Matches/Scene` | pantalla de enfrentamiento, partida con tablero 3D, muros, chat de partida y abandono |

Estado de cada caso → `python3 herramientas/ver.py casos`.

## Cómo está hecha
- MonoGame DesktopGL con controles de Gum (SAD ADR-003); vistas con modelos de vista. Reglas de Gum: E-41. Propiedades de modelos de vista: E-26 y R-17.
- Solo `BastionGame`, `GumScreenHost` y `GumClipboard` tocan los globales de Gum; las pantallas heredan de `ScreenView` (journal de José, propuesta D1).
- Idiomas es-MX y en-US en `Strings.resx`; nombres de idioma fijos en `LanguageCatalog` (Q-02a sobre E-01).
- Manejadores de eventos se llaman `Handle…`; `On…` es el método que lanza un evento (journal de José).

## Lecciones
- Un cambio de interfaz con Gum se comprueba abriendo el juego: su documentación ya falló una vez (el selector de idioma necesitaba refrescar su lista y la documentación decía que no).
- Defectos anotados sin corregir: T-05a.

---
tipo: decision
id: D-137j
fecha: 2026-11-30
autor: jose
estado: vigente
tema: interfaz
---
# D-137j · La base guarda Guest#N y el cliente lo muestra traducido
- Jose decidió (2026-11-30):
  - «Invitado» es texto de la interfaz y se traduce. Solo el número es dato.
  - D-G7 de la propuesta del CU-03:
    - La base guarda `Guest#N`. `GuestPolicy` (dominio) tiene `NicknamePrefix = "Guest#"`, `CreateNickname(int)` y `ReadGuestNumber(string)`. Este último devuelve `NoGuestNumber` (-1) si el apodo no es de invitado (R-137).
    - El cliente lo escribe con la clave `GuestNicknameFormat`: `Guest#{0}` en `Strings.resx` e `Invitado#{0}` en `Strings.es-MX.resx`.
    - Lo hace un solo ayudante, `PlayerNameText.Show`, que usan los textos armados en código. Las etiquetas enlazadas al apodo usan `PlayerNameConverter`. Son unos 17 lugares, solo los que puede ver un invitado.
    - Donde el apodo es identificador se usa el guardado tal cual: `KickPlayer`, `GetProfile`, `GetPhoto` y las comparaciones con el apodo propio.
- porqué:
  - Cada jugador ve el prefijo en su idioma.
  - La base, las bitácoras y el servidor quedan en inglés (estándar 1.3.1).
  - Ningún contrato cambia, porque `#` no es válido en un apodo registrado.
  - Técnica: archivos de recursos por cultura (Microsoft, 2026, *Resources in .NET apps*) y formato compuesto con la cultura actual (Microsoft, 2026, *Composite formatting*).
- descartado:
  - guardar solo `#N` (ilegible si se olvida un lugar y con menos de 3 caracteres);
  - mandar `IsGuest` en cada contrato con apodo (cambia los avisos de la partida);
  - `CompositeFormat.Parse`, porque el formato cambia con el idioma.
- dónde vive: PR Arclyne/bastion#51, rama `guest-account`, commit `f412b43`, sin fusionar. `GuestPolicy` (dominio), `PlayerNameText` y `PlayerNameConverter` (cliente), clave `GuestNicknameFormat`.

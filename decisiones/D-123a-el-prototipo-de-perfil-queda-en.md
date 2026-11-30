---
tipo: decision
id: D-123a
fecha: 2026-11-29
autor: angel
estado: vigente
tema: interfaz
---
# D-123a · El prototipo de perfil queda en la tarjeta propia y editar perfil
- Angel decidió (2026-11-29): ajustar la página «04 · Perfil» del canvas de alta fidelidad (D-118a) a CU-07 y CU-08:
  - tu perfil es tu propia tarjeta, la de CU-08 FA-02, con «Editar perfil» e «Historial»;
  - se dibuja `GUI_EditProfile` (CU-07), que faltaba: 32 iconos, hasta 4 enlaces, sus estados y sus avisos;
  - se quita lo que está fuera del alcance: nivel, experiencia, títulos y la gráfica de evolución del elo (DES-08), el marco (skins, D-003a), las divisiones Oro, Plata y Bronce (Angel, 2026-11-29: son de la fase posterior del modelo de datos y no existen en el código), Silenciar y Bloquear (DES-10), «Ver su partida» y las repeticiones (DES-12).
- porqué: el canvas se hizo antes del recorte de alcance.
- Claude eligió (sin aprobar):
  - el idioma preferido no va en `GUI_EditProfile`, aunque CU-07 lo pide: se cambia en Ajustes › Idioma (D-119a), que guarda el mismo dato;
  - los 32 iconos del prototipo son provisionales (8 figuras en 4 colores);
  - el marcador muestra todas las partidas entre los dos, sin la tira de las últimas 10;
  - con 4 enlaces, «Añadir enlace» se apaga en lugar de desaparecer.
- dónde vive: canvas https://claude.ai/artifact/JMdfC1XAcc8CrT2UE7M5AR, versión 1795993929-9341, tarjetas p01 a p20 de «04 · Perfil». No se revisó cómo se ven.

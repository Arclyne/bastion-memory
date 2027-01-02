---
tipo: decision
id: D-364j
fecha: 2026-12-31
autor: jose
estado: vigente
tema: seguridad
---
# D-364j · El servidor vuelve a escribir la foto de perfil
- Jose pidió (2026-12-31) proteger contra «imágenes contaminadas con código malicioso y otras formas de ataque por archivo»:
  - el servidor no guarda el archivo que llega: lo revisa completo y guarda uno nuevo solo con los píxeles;
  - una foto vieja se entrega limpia, y si está dañada sale el icono;
  - el juego mide la imagen antes de abrirla y rechaza las de más de 52 millones de píxeles.
- límite conocido: una falla desconocida en la biblioteca que abre imágenes no se puede descartar.
- dónde vive: PR Arclyne/bastion#127, fusionado el 2027-01-02. Detalle y fuentes en `bastion2.0/context/revision-perfil/07-lote-5-codigo.md`.

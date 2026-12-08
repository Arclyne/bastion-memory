---
tipo: decision
id: D-219a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
---
# D-219a · Las firmas de archivo se quedan en hexadecimal
- sobre: grupo Moderate «Use UTF-8 string literal» (4) del análisis completo de Qodana (main 1ada119); firmas de archivo como `ProfilePhotoPolicy._headerChunkType`
- Angel decidió (2026-12-04): las firmas se quedan en hexadecimal (`[0x49, 0x48, 0x44, 0x52]`) y entran a la línea base.
- porqué: así las escriben las especificaciones de PNG y JPEG, y un literal `"IHDR"u8` no se puede guardar en un campo `byte[]` sin `.ToArray()`.
- descartado: `"IHDR"u8.ToArray()` y `"Exif\0\0"u8.ToArray()`.
- dónde vive: sin cambio de código.

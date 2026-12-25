---
tipo: decision
id: D-336j
fecha: 2026-12-24
autor: jose
estado: vigente
tema: seguridad
---
# D-336j · Quitar la app avisa por correo
- Jose decidió (2026-12-24, «Acepto lo recomendado» sobre `bastion2.0/context/revision-codigo-correo/revision-propuesta-2026-12-24.md`, pregunta 7, opción A): después de cualquier baja del segundo factor, por la app o por el correo, sale un correo de aviso. Va en el lote opcional 8. Si no sale, solo se registra en log4net y la baja no se deshace.
- porqué: lo pide CU-06 RN-06, y avisa justo cuando el atacante tiene el teléfono y no el correo.
- descartado: no avisar (opción B).
- dónde vive: sin código ([[T-100j-usar-y-quitar-el-segundo-factor|T-100j]]).

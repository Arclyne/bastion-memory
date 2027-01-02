---
tipo: decision
id: D-268j
fecha: 2026-12-08
autor: jose
estado: reemplazada en parte por D-404j
tema: estandar
reglas: E-83
---
# D-268j · La excepción de 10.3.1 queda para singletons y servicios en segundo plano
- sobre: 10.3.1, [[D-253a-los-services-del-host-reciben-los|D-253a]], [[D-267j-los-singletons-y-servicios-en-segundo|D-267j]], T-88a
- Claude eligió (sin aprobar): reescribir la excepción de 10.3.1. Ya no habla de la frontera de red: vale para un singleton o un servicio en segundo plano que necesita un servicio con ámbito en cada operación. Dice además que los servicios WCF `PerCall` no entran, porque CoreWCF abre un ámbito por llamada. La descripción agrega que las guías de .NET cuentan como variante del localizador recibir una fábrica que resuelve dependencias al ejecutar.
- porqué: las citas de D-265j y D-267j. La excepción vieja partía de que el framework no permite inyectar con un ámbito por llamada, y CoreWCF 1.9.1 sí lo hace.
- también: en las referencias había dos «Microsoft (2026i)» distintas, «Pattern matching overview» y «Dependency injection guidelines», pegadas en el mismo párrafo. Las guías de inyección pasan a 2026l (se cambian sus tres citas de la sección 10). Se agregan Microsoft (2026m), «Use scoped services within a BackgroundService», y CoreWCF (2026), el código del tag `v1.9.1`. El PDF de diciembre de Angel tiene las mismas referencias, de la a a la k, así que las letras nuevas no chocan con su parche.
- dónde vive: texto en `estandar/texto/seccion-10-inyeccion-de-dependencias.md` y `seccion-14-referencias.md`. LaTeX en la carpeta `estandar v2.4` (rama `estandar-v2.4`, sin commit): `secciones/10-inyeccion-dependencias/01-inyeccion-constructor.tex`, `03-localizador-servicios.tex` y `secciones/14-referencias.tex`.
- abierto: el PDF se compila desde la rama sin el parche de diciembre, que no está en esta computadora. Ya no hace falta: la v2.8 es la final ([[D-404j-el-estandar-v2-8-es-la|D-404j]]).

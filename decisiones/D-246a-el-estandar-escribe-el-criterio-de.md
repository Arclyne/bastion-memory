---
tipo: decision
id: D-246a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
reglas: E-06, E-50, E-93
---
# D-246a · El estándar escribe el criterio de clases de un método, los nombres por dirección y las guardas con is null
- sobre: 2.2.1, 2.4.3 (nueva), 4.7.1, D-027j, D-073a, D-172a, D-198a, D-234a a D-244a
- Angel decidió (2026-12-04): el estándar escribe tres criterios que ya se aplicaban sin regla:
  - 2.4.3 y E-93 (regla nueva): una clase agrupa las operaciones de un tema; no se crea una clase para un solo método que solo pasa la llamada o solo envuelve un constructor. Una clase de un método se justifica si tiene reglas propias (como `MatchmakingDispatcher`, D-235a). Ejemplo: `SessionFactory` contra crear la sesión en `LoginService` (D-236a).
  - 2.2.1 y E-06: los nombres dicen qué significa el dato en el juego, no hacia dónde viaja; se prohíben `SendToServer`, `ToClient` o `FromServer`. Ejemplo: `TrySendToServer` contra `TrySubmitTurn` (D-073a). `To<Tipo>`/`From<Tipo>` siguen solo para convertir de tipo (D-027j).
  - 4.7.1 y E-50: un valor que solo puede ser nulo se compara con `is null` o `is not null` también en una guarda, con ejemplo de `DateTime?` (D-198a). La primera frase de E-50 se queda para comprobaciones de tipo reales.
- porqué: las decisiones de la auditoría de clases sobrefragmentadas y D-198a contradecían o rebasaban el texto, y el criterio de clases responde a la crítica del profesor de código demasiado fragmentado; escrito en el estándar queda defendible. McConnell (2004) ya estaba en las referencias y recomienda evitar clases nombradas por un verbo que solo tienen comportamiento.
- Claude eligió (sin aprobar): la redacción y los ejemplos de las tres frases; numerar la regla nueva como 2.4.3 y E-93, igual que se hizo con 3.4.2 y E-92 (D-084a). Dejar fuera del estándar lo que ya revisa `.editorconfig` sin regla escrita: clase vacía con `;` (D-216a), paréntesis en la aritmética (D-226a), sin `this.` (D-227a) y sin constructores primarios (D-191a).
- descartado: cambiar la excepción de 10.3.1 por CoreWCF, que sigue en revisión en la auditoría de sobreingeniería.
- dónde vive: `estandar/texto/seccion-02-reglas-de-nombrado.md`, `seccion-04-complejidad.md`, `seccion-00-portada-e-indice.md` y `estandar/reglas.md`. La v2.8 ya lo trae ([[D-404j-el-estandar-v2-8-es-la|D-404j]]).

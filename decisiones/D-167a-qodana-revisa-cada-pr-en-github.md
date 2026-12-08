---
tipo: decision
id: D-167a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: revision
---
# D-167a · Qodana revisa cada PR en GitHub Actions
- sobre: D-166a, T-80a
- Angel decidió (2026-12-03): correr Qodana en cada PR de Arclyne/bastion con GitHub Actions y subir el resultado a su proyecto «Bastion» de Qodana Cloud (equipo «Tecnologias para la Construccion de Software», prueba hasta el 2026-12-18).
- porqué: hasta ahora Qodana solo se corría a mano desde Rider; así cada PR trae su informe y los hallazgos nuevos sin esperar a que alguien lo corra.
- Claude eligió (sin aprobar):
  - `.github/workflows/qodana.yml` corre en PR hacia main, en push a main (para que la nube tenga la línea base) y a mano. Usa `JetBrains/qodana-action` v2026.3.2 fijado por el SHA de su commit (SonarQube Cloud marcó la etiqueta como riesgo de seguridad, regla githubactions:S7637) con `pr-mode` solo en PR, `fetch-depth: 0` y permisos `contents: read`, `pull-requests: write`, `checks: write`. El token sale del secreto `QODANA_TOKEN` del repositorio.
  - `qodana.yaml` (el que creó Rider, ahora versionado): `linter: qodana-dotnet` en Docker en vez del `ide: QDNET` deprecado; la imagen trae los SDK 8, 9 y 10. `dotnet.solution: Bastion.slnx`, perfil `qodana.starter` (Angel pidió el 2026-12-03 pasarlo a `qodana.recommended`: rama local `qodana-recommended-profile`, sin commit), `bootstrap` con `dotnet tool restore` y `dotnet restore`, y se excluye `database/`.
  - Sin compuerta de calidad (`failureConditions`): por ahora informa y no bloquea el PR.
- descartado: modo nativo con `actions/setup-dotnet` (más piezas que mantener); compilar la solución en el `bootstrap` (el paso de contenido de MonoGame con modelos FBX en Linux es un riesgo innecesario si Qodana analiza con solo restaurar).
- dónde vive: PR Arclyne/bastion#68, fusionado en main por Angel el 2026-12-03. La primera corrida (2026-12-03) se enlazó al proyecto «Bastion» de Qodana Cloud, restauró `Bastion.slnx` y subió el informe; en modo PR solo revisa los archivos cambiados y este PR solo cambia YAML, así que no analizó C#. El análisis completo en el push a main (2026-12-03) sí lee `Bastion.slnx`: 314 problemas con `qodana.starter` (más 2,980 de inspecciones sugeridas sin activar) y quedó como línea base en Qodana Cloud. Sin probar: el comentario en un PR que toque C# (T-81a).

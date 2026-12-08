---
tipo: fuente
verificado: 2026-12-04 (rama estandar-v2.4 clonada de GitHub, sigue en f5c149e; el parche de diciembre se compiló en la nube)
---
# Estándar de Codificación C# v2.4

- qué es: el estándar de codificación del equipo para Bastión. 14 secciones, 91 reglas en el PDF y 93 en el vault (E-92, D-084a; E-93, D-246a). Autores: Angel Gabriel Aguilar Hernández y José Eduardo Prior Hernández.
- vigente: sí, la v2.4 (D-005a), aunque no está fusionada.
- de dónde salió: repositorio `poijn23/tecnolgiaJuego_Estandar` (LaTeX), rama `estandar-v2.4`, commit `f5c149e` del 2026-11-05. La rama `main` de ese repositorio sigue en la v2.2 (commit `fb84ccf`).
- texto en el vault: `estandar/texto/`, una nota por sección. Es el texto que José sacó del PDF `Estandar v2.4.pdf` con `pdftotext -layout`, sin cambios salvo dos: donde decía juego de mesa 2D ahora dice 3D (D-004a), y la 5.3.1 materializa con [.. consulta] y hay una regla nueva 3.4.2 para las expresiones de colección (D-084a). Después se fueron agregando al texto del vault las decisiones de la auditoría de Qodana (D-161a, D-170a, D-175a, D-178a a D-188a) y D-246a. El PDF y el LaTeX del repositorio siguen con el texto viejo; el parche con todo eso está listo en `/mnt/project-files/estandar-latex/` para que José lo suba (T-87a).
- reglas: [[reglas]] (E-01 a E-93), una línea por regla con su sección.
- interpretaciones del equipo: decisiones con `tema: estandar` (`python3 herramientas/ver.py decisiones estandar`).
- sin leer: el LaTeX de la rama no se comparó línea por línea con el texto extraído.
- rúbricas: no están en el vault (Q-01a).

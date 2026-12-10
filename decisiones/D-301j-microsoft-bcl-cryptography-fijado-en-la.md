---
tipo: decision
id: D-301j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: seguridad
---
# D-301j · Microsoft.Bcl.Cryptography fijado en la versión corregida
- Jose decidió (2026-12-09): corregir la vulnerabilidad de la dependencia y subir el cambio a GitHub.
- porqué: el Host y sus pruebas recibían `Microsoft.Bcl.Cryptography` 10.0.2 por CoreWCF y `Microsoft.IdentityModel`, con un aviso de severidad alta (GHSA-jhxf-6qff-p2jg).
- Claude eligió (sin aprobar): fijar la 10.0.16 en `Directory.Packages.props`, junto al pin de `System.Security.Cryptography.Xml`.
- descartado: subir CoreWCF o `Microsoft.IdentityModel`, porque basta con fijar el paquete afectado.
- dónde vive: `Directory.Packages.props`, PR Arclyne/bastion#99, fusionado en main 83d2022 el 2026-12-09 tras pasar Qodana y SonarCloud.
- probado (2026-12-09): compila, pasan 4,147 pruebas, la revisión de paquetes no encuentra vulnerabilidades y una partida privada llegó a la meta con servidor y dos clientes, sin avisos en la bitácora.

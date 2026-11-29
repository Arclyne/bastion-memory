---
tipo: tarea
id: T-23j
fecha: 2026-11-27
autor: jose
estado: pendiente
grupo: probar
---
# T-23j · Crear las pruebas de los adaptadores del segundo factor
- hecho cuando: existe `tests/Bastion.Server.Adapters.Tests`, con pruebas de:
  - el TOTP, a través de `FindMatchingTimeStep` con un `ISecretProtector` falso (vectores del RFC 6238 en seis dígitos);
  - `Base32Encoder` (RFC 4648 sin relleno);
  - `AesGcmSecretProtector` (ida y vuelta, un byte alterado, otra llave).
- bloqueada por: José pidió no crear el proyecto por ahora (2026-11-27). Hoy esas comprobaciones solo se corrieron con un programa fuera de la solución.

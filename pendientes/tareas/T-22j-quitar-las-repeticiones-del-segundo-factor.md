---
tipo: tarea
id: T-22j
fecha: 2026-11-27
autor: jose
estado: pendiente
grupo: estandar
---
# T-22j · Quitar las repeticiones del segundo factor
- estado con el PR #120 (segunda revisión, caso 30, rama del PR #120, confirmado por Fable): resuelta en parte; el cliente comparte validación y texto (`Bastion.Client/Screens/TwoFactorCodeEntry.cs:11-51`), pero en el servidor siguen repetidos los `catch`, `RejectPassword`, `FindAccount`, la escritura de la bitácora y un inicio nuevo en `TwoFactorVerifier.cs:92-95, 121-124, 154-157`.
- hecho cuando: el código repetido del segundo factor queda en un solo lugar (E-46, §4.4.1):
  - `RejectPassword` y la escritura de `AccessLog`, hoy copiados en `LoginService`, `TwoFactorSettingsService` y `TwoFactorVerifier`;
  - `FindAccount`, en el verificador y en Ajustes;
  - en el cliente, la validación del código, el aviso del código rechazado y tres `catch` repetidos en `LoginCodeViewModel` y `TwoFactorSettingsViewModel`;
  - los ayudantes repetidos en `TestLoginService`, `TestTwoFactorSettingsService` y `TestTwoFactorVerifier`.
- bloqueada por: unir el registro de accesos necesita una clase inyectada (escribe en la base, E-81 §10.1.1), y los constructores ya tienen tres parámetros (E-07 §2.2.2). Va en un PR aparte del #42.

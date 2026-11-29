---
tipo: decision
id: D-105j
fecha: 2026-11-28
autor: jose
estado: vigente
tema: interfaz
---
# D-105j · Una sesión vencida en el ranking vuelve al inicio de sesión
- Jose decidió (2026-11-27): si el servidor dice que la sesión ya no vale mientras se consulta el ranking (CU-25 FA-01), el cliente vuelve a la pantalla de inicio de sesión.
- porqué: lo pide el caso de uso. Hasta ahora ninguna pantalla volvía al inicio de sesión con la sesión inválida: solo registraban la falla y la mostraban.
- descartado: mostrar solo la falla dentro del panel.
- dónde vive: PR Arclyne/bastion#43 (evento `SessionExpired` de `LeaderboardViewModel`, que atiende `Navigator`). Las demás pantallas siguen igual (T-28j).

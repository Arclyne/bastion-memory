---
tipo: pregunta
id: Q-42j
fecha: 2026-12-25
autor: jose
estado: abierta
grupo: proyecto
---
# Q-42j · Huecos 2: si se muestran los intentos que quedan del segundo factor
Qué hay que decidir: con el código por correo (PR #120), la app y el correo comparten los 3 intentos del paso (D-334j). CU-01 FA-15 paso 3 pide mostrar los intentos que quedan, pero D-296j quitó esos números de los mensajes a propósito. Hoy, tras dos fallos con la app, un código del correo mal escrito termina el paso sin aviso. ¿Qué se hace?
- A. Mantener D-296j (sin números) y corregir CU-01 FA-15; antes del último intento, avisar sin número: «Si fallas otra vez tendrás que empezar de nuevo.».
- B. Mostrar los intentos que quedan, como pide CU-01 FA-15 («Te quedan {0} intentos»), solo en el segundo factor.

Recomendación de Claude (sin aprobar): A, porque respeta la decisión de José y aun así avisa antes de perder el paso.

Qué se sabe (segunda revisión de huecos, caso 28, confirmado por Fable leyendo la rama del PR #120): el servidor ya manda los intentos restantes (`TwoFactorTranslator.cs:124`) y el cliente no los usa (`LoginCodeViewModel.cs:387-394`).

Bloquea: T-246j.

---
tipo: decision
id: D-133j
fecha: 2026-11-30
autor: jose
estado: vigente
tema: datos
---
# D-133j · El número del invitado sale de la secuencia GuestNumber
- Jose decidió (2026-11-30, D-G3 de la propuesta del CU-03):
  - El script `14_add_guest_numbers.sql` crea `dbo.GuestNumber AS INT START WITH 1 INCREMENT BY 1 MINVALUE 1 NO CYCLE NO CACHE`.
  - `IAccountRepository.TakeNextGuestNumber` lo lee con `SqlQuery<int>($"SELECT NEXT VALUE FOR dbo.GuestNumber AS Value").AsEnumerable()`.
  - `.AsEnumerable()` es obligatorio. `NEXT VALUE FOR` no se puede usar en subconsultas ni con `TOP`, y eso es lo que agrega EF si compone `.Single()` (Microsoft, 2026, *NEXT VALUE FOR*). Hay que comprobarlo en vivo en el lote 3.
  - Si la entrada falla después de pedir el número, queda un hueco. Se acepta, porque los números se consumen aunque la transacción se revierta (Microsoft, 2026, *CREATE SEQUENCE*).
- porqué: la secuencia es atómica, sobrevive a los reinicios y, con `NO CACHE`, no pierde números en un apagón. Con eso se cumple el pedido de 1, 2, 3.
- descartado:
  - `MAX + 1` con reintento (choques y una consulta con `LIKE`);
  - un contador en memoria (hay que reconstruirlo en cada arranque);
  - el `AccountId` (no da 1, 2, 3);
  - `HasSequence` con `HasDefaultValueSql`, que exige una columna nueva.
- dónde vive: PR Arclyne/bastion#51, rama `guest-account`, commit `f412b43`, sin fusionar. `database/14_add_guest_numbers.sql` y `AccountRepository.TakeNextGuestNumber`; el script ya corrió en la base local de José el 2026-11-30. El permiso `UPDATE` de la base, en `01_create_database.sql`, alcanza para `NEXT VALUE FOR`.

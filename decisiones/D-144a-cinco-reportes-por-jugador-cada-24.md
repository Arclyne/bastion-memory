---
tipo: decision
id: D-144a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: reglas
---
# D-144a · Cinco reportes por jugador cada 24 horas
- Claude eligió (sin aprobar): un jugador envía como máximo `ReportPolicy.MaximumReportsPerPeriod` reportes en `ReportPolicy.ReportLimitPeriod` (CU-27 RN-06); al pasarse, el servidor responde con los minutos que faltan y el cliente los muestra. La descripción tiene como máximo `ReportPolicy.MaximumDescriptionLength` caracteres. Sin partida ni sala, reportar al mismo jugador otra vez dentro de `ReportPolicy.UnattachedDuplicatePeriod` cuenta como duplicado (RN-03); con prueba, el duplicado es por partida o sala.
- porqué: el caso pide un límite y una longitud pero las fuentes no dan los números o se contradicen; se tomó el valor del prototipo.
- dónde vive: `Bastion.Domain.Moderation.ReportPolicy`; PR Arclyne/bastion#53, rama `report-player`, commit `8e03816` sobre main a29e21b (2026-11-30), sin fusionar.

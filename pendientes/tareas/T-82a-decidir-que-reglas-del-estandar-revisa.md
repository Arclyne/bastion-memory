---
tipo: tarea
id: T-82a
fecha: 2026-12-03
autor: angel
estado: pendiente
grupo: ahora
---
# T-82a · Decidir qué reglas del estándar revisa Qodana
- hecho cuando: Angel aprobó qué reglas E-NN se revisan solas en Qodana y cómo (`.editorconfig`, analizadores de Roslyn como CA2200, CA2201, CA1032, CA2000, CA1008 o CA1710, inspecciones de ReSharper o la lista de API prohibidas de BannedApiAnalyzers), y se implementó. Claude mandó la propuesta el 2026-12-03 en el hilo de Qodana; no se ha tocado nada.
- hallazgo: `.editorconfig` pone `max_line_length = 120` citando la 3.4.1, pero E-39 (§3.5.1) dice que el estándar no fija una longitud máxima.
- bloqueada por: la aprobación de Angel. 

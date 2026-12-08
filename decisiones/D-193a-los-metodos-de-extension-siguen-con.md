---
tipo: decision
id: D-193a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-193a · Los métodos de extensión siguen con this
- sobre: C# 14 extension blocks
- Angel decidió (2026-12-04): los 5 métodos de extensión (`AdaptersRegistration`, `ServiceRegistration` y `ActivePlayerQuery`) siguen con la forma clásica `this Tipo nombre`. La sugerencia «Convert extension methods to extension block» queda encendida, sin configurarla.
- porqué: Qodana marcó 2 notas en el PR #69. El bloque `extension` de C# 14 sirve sobre todo para propiedades y miembros estáticos de extensión, que aquí no se usan. Microsoft documenta el registro de servicios con `this IServiceCollection`, y es la forma que conocen el equipo y el profesor.
- descartado: convertir solo las dos clases marcadas, que deja dos estilos; convertir las tres y llevarlo al estándar.
- dónde vive: sin cambio de código.

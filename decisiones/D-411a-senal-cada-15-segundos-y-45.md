---
tipo: decision
id: D-411a
fecha: 2027-01-02
autor: angel
estado: vigente
tema: arquitectura
---
# D-411a · Señal cada 15 segundos y 45 de silencio para dar la conexión por perdida
- sobre: [[D-402j-una-senal-cada-15-segundos-y|D-402j]], CU-19.
- Angel aceptó (2027-01-02) los tiempos que eligió José. Con esto queda contestada la [[Q-33j-huecos-acortar-el-plazo-en-que|Q-33j]]: el juego manda una señal cada 15 segundos, el servidor la contesta y, tras 45 de silencio, da la conexión por perdida. Ahí empieza el minuto para volver.
- porqué: antes el servidor podía tardar casi tres minutos en notar el corte. Con 45 segundos se pueden perder un par de señales sin sacar a nadie por una falla breve.
- límite: quien tiene menos reloj que eso todavía puede perder por tiempo.
- consecuencia: el servidor y el juego se actualizan juntos.
- dónde vive: el PR Arclyne/bastion#133, sin fusionar.

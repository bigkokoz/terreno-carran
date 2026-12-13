# Terreno Carrán — recorrido 360

Escena 3D recorrible (Gaussian Splatting) de un terreno en Carrán, al sur del Lago Maihue.
Capturada con cámara 360 y reconstruida en 3D. Une el sector del quincho con el bosque en un solo recorrido.

## Ver el recorrido
Abre el link de GitHub Pages. Funciona en computador y en celular.

- **Computador:** `W A S D` para caminar · `Q`/`E` subir/bajar · arrastrar = mirar · rueda = acercar · `Shift` = rápido · tecla `R` = volver al inicio.
- **Celular:** menú ☰ arriba a la derecha → Modo recorrido, Volver al inicio, Mostrar/ocultar guías. Arrastra para mirar, pellizca para acercar, toca un punto para ir ahí.
- **Modo recorrido:** la cámara avanza sola por el camino que se grabó.
- **Guías:** la línea verde y los puntos marcan el recorrido; se pueden ocultar.

## Archivos
- `index.html` — visor (three.js + gaussian-splats-3d)
- `union.splat` — escena completa (computador)
- `union_movil.splat` — escena liviana (celular)
- `ruta_union.json` — recorrido y punto de inicio

# ATEDU 3º ESO · IES Jiménez de Quesada

Sitio de la materia de Atención Educativa (ATEDU) de 3º ESO: "Decisiones para
un mundo sostenible", sesiones semanales independientes en torno a los ODS.
Sitio público, sin contraseña — a diferencia del sitio de Tutoría del mismo
grupo.

## Añadir una sesión nueva

1. Abre la página del trimestre que corresponda (`trimestre-1.html`,
   `trimestre-2.html` o `trimestre-3.html`).
2. Copia la línea de ejemplo que hay entre `<!-- PLANTILLA` y `FIN PLANTILLA -->`,
   dentro de la lista de sesiones.
3. Pégala, ya sin los signos de comentario, en el lugar que le corresponda por fecha.
4. Rellena el enlace a la presentación, el título («S36 · …») y, en la
   descripción, la fecha seguida de « · » y el resumen de la sesión.
5. Guarda, haz commit y `git push`.

## Desplegar cambios

El Worker está conectado a GitHub en Cloudflare (Settings → Builds): cada
`git push` a `main` publica el sitio automáticamente en un par de minutos.
No hace falta lanzar `wrangler deploy` a mano.

## Estructura

```
index.html          → portada: qué es la materia, cómo funciona, evaluación
trimestre-1.html     → sesiones del 1er trimestre
trimestre-2.html     → sesiones del 2º trimestre
trimestre-3.html     → sesiones del 3er trimestre
presentaciones/     → una presentación HTML por sesión (sXX.html) + su CSS y JS
assets/css/common.css → estilos comunes (los mismos que CyR, con acento ocre)
assets/css/hub.css    → portada e índices de trimestre (cabecera, filas, pie)
img/                → logo y dibujos de la cabecera
favicon.svg
wrangler.toml
```

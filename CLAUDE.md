# CLAUDE.md — ATEDU 3º ESO · IES Jiménez de Quesada

## Lee esto al inicio de cada sesión antes de tocar ningún archivo.

## PROYECTO

Sitio de la materia **ATEDU (Atención Educativa) de 3º ESO C**, curso
**2026-27**. Profesor: Manuel Alonso Herrera. Centro: IES Jiménez de Quesada,
Santa Fe (Granada).

Es un sitio de asignatura como CyR, TyD o TECI: **público, sin contraseña**
(a diferencia del sitio de Tutoría del mismo grupo, que sí está protegido).
Recoge "Decisiones para un mundo sostenible": sesiones semanales
independientes en torno a los ODS, con una presentación por sesión, ordenadas
por trimestre.

El planteamiento anterior (proyecto anual "Nuestro centro sostenible", con
cuatro retos STEM por equipos y feria final) se retiró del sitio en septiembre
de 2026; sus 26 sesiones y sus presentaciones siguen en el historial de git
por si hiciera falta recuperarlas.

**Regla dura: cero datos personales, cero nombres de alumnado, en ningún
archivo, en ningún momento** — más importante aún al ser un sitio público sin
login. Si en algún momento se plantea añadir algo que pueda identificar a un
alumno concreto, hay que preguntar antes de tocar nada.

Despliegue: Cloudflare Workers Static Assets (sin `worker.js`, sin
autenticación), sirviendo el repo directamente como en `cyr1-ies-jdq` /
`tyd3-ies-jdq`. Integración con GitHub activa en Cloudflare (Settings →
Builds, rama `main`): cada `git push` despliega solo. No hace falta
`wrangler deploy` manual.

## CONVENCIONES

- HTML + CSS + JS vanilla, sin frameworks.
- Desde dic-2026 usa el mismo marco que las webs de la ESO (CSS de CyR): azul
  común (`--principal:#1B4F8A`) y el ocre dorado como color propio del curso
  (`--acento:#A6790C`), en la cabecera de la portada y en el portal. Las
  presentaciones conservan su propio CSS (`presentaciones/presentaciones.css`).
- Commit de los cambios sin esperar a que se pida explícitamente (según avanza
  el trabajo), nunca `git push` sin confirmación expresa.
- Ver `README.md` para cómo añadir sesiones.

## PLAN DE SESIONES (acordado el 29/09/2026)

Una sesión semanal e independiente por ODS. No se sigue el orden de la ONU
sino el de lo que se puede medir: primero lo que los alumnos miden en el aula,
después lo que se mide fuera, y los ODS más sociales al final, cuando ya
tengan el hábito de preguntar «¿y eso con qué número lo sabes?».

ATEDU es los miércoles. Calendario del 1.er trimestre (calendario escolar
provincial de Granada 2026-27; ningún festivo cae en miércoles, tampoco
los locales de Santa Fe, confirmado por Manuel el 30/09/2026):

- S01 · 23 sep · Qué son los ODS y de dónde salen (dada; fue bien).
- S02 · 30 sep · ODS 7 Energía: potencia/energía, mix REE 2025, tubos LED.
- S03 · 7 oct · ODS 12 Lo que tiramos.
- S04 · 14 oct · ODS 6 El agua del grifo.
- S05 · 21 oct · ODS 13 El clima ya ha cambiado.
- S06 · 28 oct · ODS 11 Cómo venimos al instituto.
- S07 · 4 nov · ODS 2 La comida que tiramos.
- S08 · 11 nov · ODS 3 Dormir, moverse, pantallas.
- S09 · 18 nov · ODS 4 Para qué sirve terminar.
- S10 · 25 nov · ODS 5 Igualdad, con números (coincide con el 25N).
- S11 · 2 dic · ODS 8 Un trabajo digno.
- S12 · 9 dic · ODS 10 Desigualdades.
- S13 · 16 dic · Repaso del trimestre.

Calendario del 2.º trimestre (hechas el 30/09/2026; vuelta el jueves 7 de enero,
no lectivos 26 feb y 1 mar, que no caen en miércoles):

- S14 · 13 ene · ODS 1 Pobreza: lejos y cerca (umbral con escala OCDE modificada).
- S15 · 20 ene · ODS 9 Lo que hay detrás de un enchufe.
- S16 · 27 ene · ODS 16 Convivir en paz (semana del 30 de enero, DENIP).
- S17 · 3 feb · ODS 15 Bosques, humedales y linces.
- S18 · 10 feb · ODS 14 Pescar sin vaciar el mar (simulador de caladero).
- S19 · 17 feb · ODS 17 Nadie lo consigue solo (AOD y 0,7 %).
- S20 · 24 feb · ¿Te fías de este dato? (eje trampa, puntos vs por ciento).
- S21 · 3 mar · Tu decisión con datos (1): la pregunta y el dato.
- S22 · 10 mar · Tu decisión con datos (2): la cuenta y la diapositiva.
- S23 · 17 mar · Presentaciones (2 minutos, temporizador en la diapositiva).

Calendario del 3.er trimestre (Semana Santa 22-28 mar; no lectivo 28 may, viernes):

- S24 · 31 mar · El móvil que llevas en el bolsillo.
- S25 · 7 abr · Lo que comemos.
- S26 · 14 abr · La ropa.
- S27 · 21 abr · Placas solares en el tejado (víspera del Día de la Tierra).
  Última diapositiva: si sobra tiempo, empieza «El niño que domó el viento».
- S28 · 28 abr · El niño que domó el viento, 2.ª parte: se termina y
  cuestionario de 10 preguntas en la propia presentación (sin vídeo).
- S29 · 5 may · ¿Coche eléctrico?
- S30 · 12 may · El agua de Granada.
- S31 · 19 may · La factura de la luz.
- S32 · 26 may · ¿Cuánto cuesta vivir solo?
- S33 · 2 jun · Una botella de plástico.
- S34 · 9 jun · El calor en el aula.
- S35 · 16 jun · Repaso y cierre del curso (antes eran dos sesiones:
  repaso y «Tu decisión del curso»; se juntaron para meter la película).

Película recomendada: la última diapositiva de casi todas las sesiones lleva
«Si te ha interesado, una película» con el título (solo el nombre, sin
enlaces). Sin recomendación: S13, S22, S27 y S28 (la película se ve en clase).

Vídeos: S01-S19 llevan diapositiva de vídeo (serie común + hueco oculto
#video-extra). S20-S23 y todo el 3.er trimestre van sin vídeo, a propósito;
se puede añadir con la misma diapositiva si Manuel encuentra uno.
Datos a revisar antes de dar cada sesión del 3.er trimestre: embalses (S30),
precios de la luz (S31), alquiler (S32) y producción solar (S27, estimación
de 1.600 kWh/kWp al año, sin comprobar con PVGIS).

Criterios que se mantienen en todas:
- Datos reales con fuente citada en la diapositiva; lo que sea estimación,
  marcado como estimación.
- Presentación en `presentaciones/sXX.html` con el sistema del sitio
  (presentaciones.css + presentaciones.js); los clics en elementos
  interactivos llevan stopPropagation para no pasar de diapositiva.
- Cuestionario final para resolver en voz alta entre todos.
- ODS 1 (pobreza): cuidado con que puede haber alumnos del grupo en esa
  situación; diseñarla con datos agregados, nunca personales.

## ENTORNO DE TRABAJO (desde oct-2026)

- **Equipo principal: el portátil de Manuel** (Windows 10). Los repos están en `C:\Users\Manuel\Documents\Webs\<repo>`; desde la terminal de Claude, en `~/mnt/Webs/<repo>`. El PC de casa de sus padres queda de reserva: si se trabaja allí, primero Pull.
- **Git:** Claude hace el commit (nombre y correo ya configurados en el repo). **El push no**: la terminal no tiene las credenciales de GitHub. Al terminar, avisar a Manuel para que pulse «Push origin» en GitHub Desktop.
- **Archivos `.lock`:** sin permiso de borrado, Git deja `.lock` y `tmp_obj_*` dentro de `.git/` y luego GitHub Desktop falla. La primera vez, pedir permiso de borrado sobre la carpeta `Webs` y limpiar solo los que haya dejado la propia sesión, nunca uno que pueda estar usando GitHub Desktop.
- **Hook de pre-push:** este repo no tiene.

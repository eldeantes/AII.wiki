## Gestión de incidencias(Calzado)
Para todo el proceso referidos a incidencias, ya sea desde el momento en el que se reporta hasta que se finaliza, la herramienta utilizada para ello ha sido GitHub. Ahora vamos a explicar todo el ciclo de vida que se llevó a cabo. 

Decir previamente que toda la información que se compartió de cara a llevar a cabo una incidencia debió ser proporcionada en Inglés. Además, el proceso llevado a cabo ha sido el mismo para la gestión de incidencias internas y externas.

### 1.  Reporte de la incidencia

Cuando sucede una incidencia, la persona que da el reporte tenía que dirigirse al siguiente enlace: https://github.com/EGC-Decide/locaste/projects/1. A continuación mostramos hacia donde nos redirige.

![Ilustración 2: Tablero de Notas](https://i.imgur.com/xXdJCu4.png)
<p align="center">
  Ilustración 2: Tablero de Notas
</p>

Aquí podemos observar primero, todo el conjunto de notas referidas a issues que ha llevado a cabo el proyecto. Como segundo, podemos ver los diferentes estados por los que pasó una Issue, el cual se representan en GitHub como tableros. Enumerados serían:

#### 1.1 Estados Issue

1. To do: La incidencia ha sido creada por la persona que ha encontrado o un problema en el proyecto o una necesidad.
2. WIP (Work In Progress): Una vez el coordinador del subsistema correspondiente la ha aceptado, la persona encargada a ello empieza a trabajar en el plazo previamente descrito en el estado 1.
3. In Review: El trabajador de la issue informa al coordinador y este hace una prueba de cómo de acabado está haciendo pruebas de ello.
4. Done: Una vez el coordinador acepta el trabajo realizado, se encarga de informar a los demás coordinadores de que ya está el trabajo hecho y lo une con el resto del proyecto.

Así pueden resumirse los pasos que se llevaron en la realización de una issue. Durante la explicación referenciamos cada uno de ellos.

Volviendo al paso 1. La persona en esta vista, tuvo que dirigirse al tablero “To do” para añadir una nueva nota (pulsando +) en la que ponía como título de esta un breve resumen de la necesidad o problema y en la descripción toda la información posible que pudiera ayudar a el análisis del problema y cómo actuar ante él.

<p align="center">
   <img width="360" height="200" src="https://i.imgur.com/zeyAgdp.png">
   <br>
   Ilustración 3: Crear Nota
</p>

Una vez la crea pulsa “...” para convertirla en issue y poder dotarla de etiquetas que muestren la categoría, prioridades y un rol que se asigne a ella.

Una vez pasamos de nota a issue vemos lo siguiente.

![Ilustración 4: Issue](https://i.imgur.com/fouOE9d.png)
<p align="center">
   Ilustración 4: Issue
</p>

Aquí debió aportarse información adicional si fue necesaria y en el apartado “Labels” se añadió cada una de las etiquetas para describir lo que hemos hablado anteriormente. Se pueden enumerar de la siguiente manera:

####Categorías

Se emplean las que ya trae GitHub, estas son:

* bug: La incidencia describe un fallo de programación en el software.
* duplicate: Ya existe otra incidencia que describe los mismo que ésta.
* enhancement: Una solicitud de mejora en el software.
* good first issue: Esta incidencia es idónea para un desarrollador del equipo junior, o con menor experiencia en el software.
* help wanted: Esta incidencia describe una petición de ayuda.
* invalid: Esta incidencia es incorrecta, refleja una petición que no tiene sentido.
* question: Esta incidencia describe una pregunta a responder para el equipo de desarrollo.
* wontfix: Esta incidencia no tiene solución posible. Se emplea cuando se describe como incidencia un comportamiento que parece ser defectuoso, pero que en realidad es una funcionalidad. También se puede emplear para una incidencia que describe un problema, para la que no existe solución posible. Hay que tener una buena razón para etiquetar una incidencia de esta manera.

Además, se han añadido etiquetas para marcar qué subsistema está encargado de la incidencia, por lo tanto existen las siguientes:
* auth: subsistema de autenticación.
* cabin: subsistema de cabina de votación.
* census: subsistema de censo.
display: subsistema de visualización.
postproc: subsistema de post-procesado de votos.
voting: subsistema de votación.

Prioridades

Los tipos de prioridades que existen son los siguientes:
critical: máxima prioridad lo que requiere que se solucione de inmediato.
high: requiere que se solucione en el periodo de tiempo de uno a tres días.
neutral: requiere que se solucione en un periodo de tiempo de tres a siete días.
low: no se requiere un tiempo de solución específico y es posible ni siquiera solucionarlo.

Luego en el apartado “Assignees” se definía al dueño y al encargado de la incidencia.


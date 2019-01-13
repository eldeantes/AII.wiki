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

#### 1.2 Categorías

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

#### 1.3 Prioridades

Los tipos de prioridades que existen son los siguientes:
critical: máxima prioridad lo que requiere que se solucione de inmediato.
* high: requiere que se solucione en el periodo de tiempo de uno a tres días.
neutral: requiere que se solucione en un periodo de tiempo de tres a siete días.
* low: no se requiere un tiempo de solución específico y es posible ni siquiera solucionarlo.

Luego en el apartado “Assignees” se definía al dueño y al encargado de la incidencia.

### 2.  Incidencia en desarrollo 
Una persona que quiso llevar a cabo la solución de la incidencia tenía que informar a su coordinador para poder realizarlo y este ponerse en contacto con los demás jefes para que pudieran estar al tanto de la situación de esta. Una vez se aceptó la nota (guardada en la web de la ilustración x) debía moverse al siguiente estado: WIP definido anteriormente en el paso 1.

Durante el desarrollo de una incidencia se llevaron a cabo procesos de “gestión del código fuente”, más información en el apartado con el título.

### 3. Revisión de la incidencia

Una vez el encargado de la incidencia consideraba solucionado el problema, informaba nuevamente al coordinador de su subsistema y la nota pasaba a la tabla de “In review”. Entonces, coordinador comenzaba con las labores de revisión en las cuales, probaba el trabajo realizado y hacía una serie de pruebas para validar que se cumplía con lo requerido e incluso se comunicaba con el dueño de la incidencia para validar el criterio de aceptación que se exigía. 


### 4. Revisión de la incidencia

Cuando se tiene plena garantía de que el trabajo está bien hecho, se llevaban a cabo procesos de “Integración Continua” (Ver el apartado con este título) y el coordinador del subsistema al que se refería la incidencia la cerraba y la nota pasaba al estado “Done” (Ver el tablero en la ilustración x).

##Gestión de la construcción e integración continua(Calzado)
Para llevar a cabo la construcción e integración continua hemos empleado la herramienta Travis CI. Más información en:  
### 1.Dependencias

Para la construcción de dependencias de herramientas, cada subsistema que ha ido necesitando instalar nuevos paquetes o librerías lo ha escrito en el archivo “requirements.txt” para que los demás pudiéramos tener instalados dichos componentes también escribiendo: https://1984.lsi.us.es/wiki-egc/index.php/Travis_CI_para_integraci%C3%B3n_continua

`-pip -r requirements.txt`

o para los que usan python3

`-pip3 -r requirements.txt`

### 2. Instalación Travis CI
Para incluir la herramienta para la construcción y pruebas de nuestro código creamos el fichero “.travis.yml” cuyo contenido se muestra a continuación.

![](https://i.imgur.com/DbNgADs.png)

<p align="center">
  Ilustración 5: .travis.yml
</p>

Una vez teníamos el archivo en la raíz del repositorio, ya podíamos iniciar la build de Travis, aparecía de la siguiente manera:

![](https://i.imgur.com/makZVUs.png)

<p align="center">
  Ilustración 6: Travis CI: Build
</p>

### 3. Estructura de Integración

El modelo de integración empleado ha sido “Sandwich” como se puede ver en la Ilustración x. Esto ha sido así debido a los diversos módulos que componían decide y a la necesidad de realizar cambios por todos los equipos. De esta forma se fueron integrando cambios según los distintos subsistemas querían, eso sí, siempre se informaba previamente a los demás coordinadores

<p align="center">
   <img width="560" height="200" src="https://i.imgur.com/hNZPxMZ.png">
   <br>
   Ilustración 7: Modelo de Integración
</p>

### 4. Proceso

Tras realizar una subida a alguna de las ramas principales de cada subsistema (aunque podía usarse en otra rama si se consideraba necesario), se usaba la herramienta Travis CI para realizar las pruebas del proyecto, en caso de que los test no dieran un resultado positivo, no se debía realizar ningún merge con la rama master hasta que el error estuviera solucionado. Tras la ejecución de los test, independientemente del resultado se notifica mediante correo electrónico a cada miembro el resultado. 

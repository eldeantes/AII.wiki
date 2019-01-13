# Decide-Locaste-Autenticación
## Grupo: 2  
## ID de Opera: 110  
## Miembros del grupo:
* [Abreu Vázquez, Francisco Javier](https://github.com/franabreu): 5
* [Borge Sánchez, Santiago](https://github.com/santiborge97): 5
* [Calzado Llamas, Ángel Manuel](https://github.com/angcallla): 5
* [Mármol Fernández, Ángel María](https://github.com/eldeantes): 5
* [Rus Pegalajar, Luis](https://github.com/iNSDX): 5  
## Enlaces de interés:
* [Repositorio de código](https://github.com/EGC-Decide/locaste)
* [Rama autenticación](https://github.com/EGC-Decide/locaste/tree/authentication)
* [Sistema desplegado](https://locaste-decide.herokuapp.com)
* [Herramienta integración continua](https://travis-ci.org/EGC-Decide/locaste) [![Build Status](https://travis-ci.org/EGC-Decide/locaste.svg?branch=master)](https://travis-ci.org/EGC-Decide/locaste)
* [Gitflow](https://es.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) 
* [Trabajo en Opera](http://opera.eii.us.es/egc/public/trabajo/ver/id/110)

***

## Índice
1. [Resumen](#Resumen)
1. [Introducción y contexto](#Introducción-y-contexto)
1. [Planificación del proyecto](#Planificación-del-proyecto)
1. [Entorno de desarrollo](#Entorno-de-desarrollo)
1. [Gestión de incidencias](#Gestión-de-incidencias)
1. [Gestión de la depuración](#Gestión-de-la-depuración)
1. [Gestión del código fuente](#Gestión-del-código-fuente)
1. [Gestión de liberaciones, despliegue y entregas](#Gestión-de-liberaciones,-despliegue-y-entregas)
1. [Mapa de herramientas](#Mapa-de-herramientas)
1. [Ejercicio de propuesta de cambio](#Ejercicio-de-propuesta-de-cambio)
1. [Conclusiones y trabajo futuro](#Conclusiones-y-trabajo-futuro)

***

## 1. Resumen

Nuestro proyecto se centra en mejorar el módulo de autenticación añadiéndole nuevas funcionalidades y ofreciendo estos servicios a los demás subsistemas.  
El principal problema que tenía el sistema base respecto a este módulo era que no existía la posibilidad de que una persona pudiera registrarse en la aplicación, teniendo que hacerlo el administrador. Así que, tras dar solución a este problema, seguimos añadiendo otras funcionalidades que fueran útiles para el usuario. Se han implementado solo algunas de las mejoras pensadas, por lo que hay espacio de mejora en el caso de continuar con el proyecto.

## 8. Gestión de liberaciones, despliegue y entregas

A continuación se explicará cómo se han llevado a cabo las liberaciones, el proceso de despliegue y la entrega del proyecto:

* En cuanto a las liberaciones, siempre irán relacionadas a una tag. Las tags hacen referencia a las distintas versiones 
  del proyecto y están enlazadas con commits.
  Para más información acerca de cómo administrar las liberaciones en Github 
  [ver](https://help.github.com/articles/creating-releases/).  
  Se puede ver un ejemplo de liberación en LINK. (VERIFICAR)
  * La licencia elegida para el proyecto Decide-Locaste es una licencia de tipo copyleft, en concreto la 
    [AGPL 3.0](https://www.gnu.org/licenses/agpl-3.0.en.html). Esta licencia entre otras cosas especifica que el trabajo 
    desarrollado a partir de código que esté bajo ella debe seguir teniendo la misma licencia. Por lo tanto, no podemos 
    cambiarla ya que el proyecto parte de un fork de Decide que 
    cuenta con una licencia de este tipo.

* Sobre la política de nombrado e identificación que hemos seguido para las versiones de los entregables, el patrón 
  utilizado es del tipo X.Y.Z. Donde:
  * X: representa un cambio sustancial en funcionalidad.
  * Y: representa un cambio menor en funcionalidad.
  * Z: no representa un cambio en funcionalidad, pero si la solución de bugs o cambios menores en el proyecto.

* El proceso seguido para el despliegue automático de la aplicación se iniciará una vez haya pasado correctamente las 
  pruebas de integración continua. Para que este proceso forme parte de las fases de integración continua, hay que seguir 
  una serie de pasos:  
  1. Crear una nueva app en Heroku, configurar el Procfile y realizar los cambios necesarios al archivo _settings.py_.
     [Más información.](https://1984.lsi.us.es/wiki-egc/index.php/Despliegue_(Heroku))
  2. Añadir la información necesaria al archivo _.travis.yml_ para la creación de un nuevo trabajo asociado a la 
     plataforma de despliegue, en este caso Heroku. Este nuevo trabajo se deberá ejecutar una vez los tests de la 
     aplicación hayan pasado correctamente. En el trabajo se deberá indicar entre otras cosas la api_key de Heroku, la 
     cual podemos obtener estando logeados en la cuenta de Heroku con la que hemos creado la app en el primer paso, 
     estando en la carpeta del repositorio de Github y utilizando el comando `travis encrypt $(heroku auth:token)`  

  También habría que configurar varias opciones en la web de Heroku, un tutorial útil para entender estos pasos puede ser 
  [este](https://medium.com/@felipeluizsoares/automatically-deploy-with-travis-ci-and-heroku-ddba1361647f). Una vez 
  configurado todo lo necesario, al realizar un push a la rama master veremos como pasa automáticamente por las diferentes 
  fases hasta desplegarse.  
  (PONER FOTOS EVIDENCIA TRAVIS CON HEROKU)  
  En el caso de querer crear un super usuario de Django, estando logeados en la cuenta propietaria de la app se utilizaría 
  el comando `heroku run -a appname 'cd decide && python manage.py createsuperuser'`

* Para la entrega del proyecto, cada equipo de Decide-Locaste rellenará un formulario de Microsoft Office con la 
  información correspondiente sobre:
  * Nombre del proyecto
  * Usuarios de git de los miembros del equipo utilizados para hacer los commits
  * Incrementos realizados por cada miembro.
  * URL del trabajo en Opera
  * Tutor
  * Subsistemas con los que se ha integrado
  * URL del repositorio del código del proyecto
  * URL del diario del grupo
  * URL de la documentación del proyecto (este documento)

Para finalizar esta sección, comentar que aunque en un primer momento se habló de realizar más liberaciones, al final solo se ha hecho una y se deberían haber hecho más habitualmente, ya que estas no suponen un problema a la hora de desarrollar el proyecto.

## 10. Ejercicio de propuesta de cambio

A continuación se explicará paso por paso como se llevó a cabo un incremento, en concreto el de añadir la opción para poder registrarte en la aplicación. En el sistema base de Decide solo el administrador puede crear nuevos usuarios que pudieran votar. Por ello, se pedía que una persona pudiera registrarse por sí sola sin la necesidad del administrador.

En nuestro caso como también queríamos incluir en un futuro el inicio de sesión con redes sociales, decidimos cambiar la API de autenticación ya que la que viene de base no lo permite.  
Creamos la issue, le asociamos las etiquetas correspondientes y la incluímos en el proyecto. En los commits relacionados con esta issue, la referenciaremos p. ej. #2. La ponemos en WIP ya que vamos a empezar a trabajar sobre ella.  
Con la rama authentication creada en el repositorio local y remoto, lo primero que debemos de hacer es `git checkout authentication`, para que los cambios se realicen sobre esa rama.  
Después, usando la consola, instalamos los paquetes [django-rest-auth](https://django-rest-auth.readthedocs.io/en/latest/) y [django-allauth](https://django-allauth.readthedocs.io/en/latest/) mediante los comandos  
`pip install django-rest-auth` y `pip install django-allauth`.  
También deberemos de incluir estos dos paquetes en el _requirements.txt_ para que a las demás personas también se les instalen al introducir el comando `pip install -r requirements.txt`.

Añadimos `rest-auth, django.contrib.sites, allauth, allauth.account` y `rest_auth.registration` a la lista de `INSTALLED_APPS` y `SITE_ID = 1` en el archivo _settings.py_ de Django.  

```python
INSTALLED_APPS = [
   ......,
   'rest_auth',
   'rest_auth.registration',
   'django.contrib.sites',
   'allauth',
   'allauth.account',
   ......
]

SITE_ID = 1
```

En el archivo _urls.py_ de authentication metemos dos nuevas URL `path('signup/',include('rest_auth.registration.urls'))` que apunta a la API a la que se le enviarán los datos en JSON y `path('sign-up/', SignupView.as_view(), name="signUp")` a la que asociaremos un 
[html](https://github.com/EGC-Decide/locaste/blob/master/decide/authentication/templates/signup.html) en el que se creará:
* Un formulario para que el usuario introduzca los datos necesarios para registrarse
* Métodos en JavaScript para mandar y recibir información sobre el usuario.

Haremos `python manage.py migrate` para crear lo necesario en la base de datos.
Ahora para subir estos cambios a la rama authentication del repositorio remoto haríamos:

```
git add .  
git commit -m “-Este mensaje dependerá del formato de los commits acordado-”  
git push
```  

Con esto, y si no hay que resolver conflictos, tendríamos la función de registro en el repositorio remoto para que los demás utilicen nuestro código. Ahora nos pasariamos a la rama dev mediante el comando `git checkout dev` , actualizamos la rama en local con `git pull` y hacemos `git merge authentication` para integrar los cambios realizados anteriormente con la rama dev. Haríamos `git push` para subir los cambios en este caso a la rama dev. Por último, el coordinador de alguno de los subsistemas deberá hacer y aceptar un Pull Request de dev a master para integrar los cambios realizados en dev con la rama master.

En el caso de usar una herramienta de integración continua, como TravisCI, al hacer un push a una rama o al crear un Pull Request se ejecutarían los tests de la aplicación y si el resultado no es correcto, deberíamos solucionarlo. Si además de esto contamos con despliegue automático en una plataforma como Heroku, no solo se ejecutarían los tests sino que si los pasa y el push se realiza a la rama master, habría una fase de despliegue y podríamos finalmente ver nuestra aplicación desplegada en remoto.

Para finalizar, una vez que el código esté en master, la issue se dará por cerrada automáticamente si se ha hecho lo necesario para ello en el commit o la cerraríamos manualmente para evitar confusiones.

## 11. Conclusiones y trabajo futuro

En general y gracias también al trabajo realizado por los demás subsistemas de Locaste, hemos mejorado bastante el sistema base de Decide. Comentar también que el no tener equipos dedicados al desarrollo de la mixnet o al subsistema de store ha hecho que los demás equipos tengamos que haberle dedicado algo de tiempo también a estos módulos.
 
Como mejoras a realizar en el futuro relacionadas con el subsistema de autenticación se propone:
* Incorporar la opción de resetear la contraseña, ya que ahora mismo si se comete un error durante el registro en ella, no 
  se puede cambiar.

* Hacer obligatorio el campo “email” de los usuarios en el registro para hacer que lo
  verifiquen mediante un enlace a esa dirección de correo.

* Unificar las cuentas (local y social) en una, de forma que puedas iniciar sesión con un usuario local con un determinado 
  email y si se quiere, también se podría iniciar sesión mediante redes sociales a la misma cuenta si tiene el mismo email 
  asociado.

 
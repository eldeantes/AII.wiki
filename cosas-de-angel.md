## Entorno de desarrollo
Durante el desarrollo del proyecto cada miembro ha usado uno de los dos siguientes IDE:

* [Visual Studio Code](https://code.visualstudio.com/), el IDE gratuito de Microsoft. La versión usada por los integrantes ha sido la [1.30](https://code.visualstudio.com/updates/v1_30).

  Para instalarlo, basta con seguir los pasos indicados en el ejecutable que se puede descargar en la web. 
  Además de usarlo para programar en python, también se ha hecho uso de la integración del IDE con git para agilizar los 
  procesos de gestión de código.


* [Atom](https://atom.io/)(versión 1.34.0). Por sí solo, Atom no es un entorno de desarrollo. Para convertirlo en uno, se han añadido los paquetes indicados en [Atom IDE](https://ide.atom.io/).

  Una vez que se descargue y se instale Atom, tendremos que añadir los paquetes indicados en el enlace anterior para 
  convertirlo en un entorno de desarrollo.
  Para ello, seleccionamos la opción “Install Package” en la pestaña de bienvenida. En la nueva ventana, deberemos 
  introducir el nombre de los paquetes a instalar:
    1. Paquete atom-ide-gui (versión 0.13)
    2. Paquete ide-python (versión 1.2.0)

Al tratarse de una herramienta desarrollada por GitHub, Atom no necesita ningún paquete externo para integrarse con git.




## Gestión de depuración
Para la gestión de la depuración de código, hemos seguido el siguiente procedimiento:

Cuando un usuario encuentra un bug en el sistema que quiera notificar, crea la Issue con los siguientes datos:

**Fecha de inicio**: dd/mm/YYYY

**Descripción**: Descripción detallada del problema. Salvo que la forma de obtener el bug sea un caso excepcional, el esquema a seguir, como podemos ver en la [wiki del grupo](https://github.com/EGC-Decide/locaste/wiki/Gesti%C3%B3n-de-las-incidencias#pasos-que-reproducen-el-problema), es el siguiente:

>     1.x
>     2.y
>     3.z

>    _Salida esperada. Salida real:_
>    _Versiones y sistema operativo que se usa:_
>    _Información adicional:_

Además, la issue tendrá que tener la etiqueta asignada de bug, la etiqueta del módulo o módulos implicados y la etiqueta de prioridad: critical, high, neutral o low.

A partir de ese momento, la gestión de la issue se realiza según lo expuesto en el apartado anterior.
Podemos ver un ejemplo de gestión de depuración en la issue [#77](https://github.com/EGC-Decide/locaste/issues/77).



## Mapa de herramientas

   ![Mapa de herramientas](https://i.imgur.com/I52MvUA.png)


Las aplicaciones usadas para la gestión de la configuración han sido **Travis CI, git, GitHub y Heroku.**

Mediante el repositorio **git **proporcionado por **GitHub**, el equipo ha gestionado el código de la aplicación y sus incrementos. Mediante la relación entre **git **y **GitHub**, se han podido realizar mejoras, crear y cerrar issues, asignar tareas o identificar y arreglar bugs.

Con cada push de **git **al repositorio remoto, se ha usado **Travis CI** para crear la build de la versión y ejecutar automáticamente los tests. En **GitHub **se ha podido acceder al resultado de dichos tests, así como ver los resultados de cada commit que se hizo.

Finalmente, el código de la versión final de la aplicación se ha desplegado en la nube mediante **Heroku**. Se puede acceder a la aplicación mediante [este enlace](http://locaste-decide.herokuapp.com/).

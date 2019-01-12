## Gestión del código fuente

En cuanto a la gestión del código fuente la herramienta que hemos usado es Git como repositorio.
 
Con respecto a la frecuencia y cómo hacer commits, decidimos ponernos de acuerdo con el resto de subsistemas, con lo que establecimos un formato para realizar dichos commits:

**Estructura de los commits:**

Los commits deberán seguir el siguiente formato:

[Tipo]: <Breve descripción>.

<Más información, si es necesario>

El título del commit no debe superar los 80 caracteres, si fuera necesario extenderse más se usaría el apartado destinado a añadir más información.


**Tipos de commits:**

_feat_ (nueva característica)

_fix_ (corrección de bug)

_docs_ (Cambios a documentación)

_style_ (formateo de código o cambios en el estilo del mismo)

_refactor_ (Refactorización del código)

_test_ (Relacionado con tests)

_chore_ (No hay cambios en el código)



La frecuencia de los commits no seguía una regla concreta, si no que se dejaba a juicio de cada miembro, normalmente todos hacíamos commit cuando veiamos que teníamos algo funcionando, aunque luego tuviera que ser modificado en caso de errores. Aquí puede verse un ejemplo de commit el cual sigue el formato antes mencionado ver.

La forma de gestionar el repositorio de código era similar a un modelo centralizado en el que todos los miembros trabajaban contra un mismo repositorio central compartido.

<p align="center">
  <img src="https://i.imgur.com/zfR9bgQ.png">
</p>

<p align="center">
  Ilustración 5: Modelo centralizado
</p>

Para llevar a cabo de forma correcta la integración lo hacíamos mediante ramas. Podemos verlo de forma más clara en la Ilustración 5 con un ejemplo de nuestro subsistema. La rama principal era el “master” donde todo lo que había funcionaba y estaba correctamente integrado. Luego había otra rama de desarrollo llamada “dev” en la que se subían las funcionalidades de manera aislada y se realizaba la integración, con el objetivo de detectar fallos antes de llevarlo a master (Para llevar algo de la rama dev a la rama master se hacía mediante pull request, el cual era aceptado por un coordinador de subsistema, que normalmente era aquel que lo crea). A continuación teníamos una rama por cada subsistema, donde cada equipo trabaja de forma aislada y llevaba a cabo sus funcionalidades. Por último de forma opcional se podía crear una rama por funcionalidad para desarrollar ahí la funcionalidad concreta antes de llevarla a la del subsistema. 

<p align="center">
  <img src="https://i.imgur.com/uzZSbvr.png">
</p>

<p align="center">
  Ilustración 5: Modelo centralizado
</p>


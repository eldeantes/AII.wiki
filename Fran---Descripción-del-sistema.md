## Descripción del sistema (Fran)
Decide es un **sistema de voto electrónico** educativo que implementa un sistema básico de votación electrónica con voto secreto y criptográficamente seguro punto a punto. Además, es un **sistema modular y extensible** basado en subsistemas (módulos).

Este sistema de **software libre** (código en https://github.com/wadobo/decide) aporta una implementación de referencia y permite su extensión en cualquier tecnología cumpliendo una API web básica. 

Decide consta de 8 **módulos independientes**, los cuales no dependen de un lenguaje de programación y están **conectados mediante APIs**. Gracias a esto podemos distribuir la carga en diferentes máquinas y se simplifica a la hora de abordar una tarea concreta.

<p align="center">
  <img src="https://i.imgur.com/pdr1tQ7.png">
</p>

<p align="center">
Ilustración 1: Módulos de Decide
</p>

Como podemos observar en la ilustración, decide se divide en 8 módulos conectados entre ellos más un módulo base que se encarga de las funcionalidades comunes.

A continuación, describiremos la funcionalidad de cada uno de estos módulos.

**1. Auth (autenticación)**

Permite la autenticación de los votantes.

**2. Census (censo)**

Este módulo se encarga de guardar quién puede votar y quién ha votado.

**3. Voting (votación)**

En este módulo se definen las votaciones (preguntas, opciones, tipo de voto, etc).

**4. Booth (cabina)**

Booth se encarga de la cabina de votación en la que entrará el votante para emitir su voto.

**5. Mixnet**

Éste módulo se encarga de la parte criptográfica. La mixnet sería una red de ordenadores (1 a n), los cuales generan una clave compartida para cifrar votos, por lo que solo se podrán descifrar los votos, una vez todas se pongan de acuerdo. En el recuento, el votante se desliga del voto, ya que cada autoridad realiza un barajado y se lo pasa a la siguiente, anonimizando el voto.

**6. Postproc (postproducción)**

Realiza el postprocesado del voto, utilizando los resultados del recuento para generar un resultado coherente al tipo de votación.

**7. Visualizer (visualización)**

Visualizador de datos. Parte de frontend en la que mostramos de la forma más visual posible los resultados obtenidos.

**8. Store**

Se encarga de almacenar los votos cifrados.


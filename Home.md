# Bienvenido a la wiki de rqt_env! (sorry, it's spanish)

## ¿Qué es rqt_env?
`rqt_env` es un plugin para ROS diseñado en Python que ayuda a configurar las variables de entorno de este framework haciendo uso de una GUI (Graphical User Interface). `rqt_env` administra las variables de entorno de ROS, validando la existencia de ciertos valores requeridos por la configuración. Además, `rqt_env` permite la gestión y un fácil intercambio entre diferentes propiedades de robot previamente almacenadas por el usuario.  

## ¿Para qué sirve rqt_env?

`rqt_env` fue desarrollado para lo siguiente:

* Evitar errores humanos al incluir o modificar variables de entorno de ROS en archivos que guarden de manera permanente valores de entorno del sistema operativo y que puedan afectar las propiedades de otros software (por ejemplo, `.bashrc` o `profile.d`).
* Gestionar de manera dinámica el cambio de configuraciones de diferentes robots almacenados por el usuario
* Descentralizar el uso de archivos `.bashrc` (o similares)

## ¿Qué problema resuelve rqt_env?
Las variables de entorno permiten almacenar valores de las aplicaciones de manera que el sistema operativo pueda hacer uso de aquellas para diferentes tareas. Para que estas variables persistan de forma permanente, es de gran ayuda la utilización de diversos tipos de archivos que permiten almacenar tales valores. Por ejemplo, `.bashrc`, `/etc/environment`, `/etc/profile.d/`, entre otros. 

Al hacer uso de ROS y según lo expuesto en la misma [comunidad](http://answers.ros.org/question/122666/setting-up-ros-where-to-put-environment-variable/) de este framework, los valores para las variables de entorno de ROS pueden ser configuradas dentro del archivo `.bashrc`, para luego aplicar el comando `source` sobre ellas de modo que cada vez que se abra una nueva terminal, los cambios tengan efecto sobre el sistema.

Sin embargo, la acción descrita anteriormente podría no estar exenta de errores humanos ya que el archivo `.bashrc` también posee configuraciones de otras aplicaciones, por lo que modificar una de éstas generaría estados no esperados los cuales serían difícilmente detectables. 

![rqt_env](https://github.com/hsarmiento/rqt_env/blob/master/wiki_img/procesoactual.png)

## ¿Que principios de diseño posee rqt_env?
* `rqt_env` está desarrollado con las herramientas y módulos propios de la configuración de ROS, por ejemplo, Python 2.5 o superior (y sus respectivas librerías estándares), `rqt`, entre otros.
* Uso innecesario de librerías externas.
* Protección de variables de entorno de otras aplicaciones.
* Optimización en la configuración y selección de robot al realizar esta tarea de manera dinámica y a través de una GUI.

## ¿Cómo alcanza los objetivos rqt_env?
* Desarrollo de una GUI para la configuración dinámica de variables de entorno de ROS para distintos robots.
* Intercambio rápido y sencillo entre diversos robots previamente configurados.
* Validación de ciertas variables necesarias para la configuración de un robot.
* Utilización de archivo `XML` para almacenar los valores añadidos, editados o eliminados dentro de la GUI.
* Exportación de datos del archivo `XML` hacia un `.bash` adicional que es incluido en el `.bashrc` de modo que este no sufra modificaciones de forma directa.

![rqt_env](https://github.com/hsarmiento/rqt_env/blob/master/wiki_img/arquitectura.png)
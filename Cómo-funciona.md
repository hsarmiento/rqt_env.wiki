La presenta imagen representa la interacción de las diferentes clases que compone **rqt-env**.

* La clase **env**, implementa funcionalidades que permite iniciar y cerrar la aplicación.

* La clase **env_widget**, implementa la funcionalidad para la administración de las variables propias de ROS y la lista de robots. Así mismo, implementa la funcionalidad de exportar el archivo `.htbash` e incorporar en el archivo `.bashrc`.
 
* La clase **env_dialog_robot**, implementa funcionalidades para la administración de las variables de los diferentes robots, además incorpora las funcionalidades para gestionar la funcionalidad del CRUD de XML de las variables de ROBOT.

* La clase **env_os**, esta clase es la encargada de realizar el parseo entre el archivo XML y `.htbash`. Para su posterior exportación  de las variables de entorno. 

* La clase **xml_info**, esta clase es la  encargada de gestionar toda la funcionalidad del CRUD del XML de las variables generales de ROS.

![Diagrama de secuencia rqt_env](https://github.com/hsarmiento/rqt_env/blob/master/wiki_img/secuencia.PNG)

La interacción inicia a partir de la clase  `env` el cual invoca la visualización de la ventana principal mediante la clase  `env_widget`, quien es la encargada de cargar los datos pre configurados almacenados en el archivo XML. La clase `env_widget` también invoca a la clase a la clase `env_os` quien es la encargada de gestionar el parseo entre el archivo XML y `.htbash` para su posterior incorporación en el archivo `.bashrc`.

La ventana principal permite eligir dos opciones: configurar las variables propias de ROS, que mediante la clase `xml_info` gestiona las operaciones del CRUD al XML; y agregar y/o modificar las variables de los robots, para administrar las configuraciones de los robots se invoca mediante la clase `env_dialog_robot` el mismo que gestiona sus propias operaciones CRUD del XML.
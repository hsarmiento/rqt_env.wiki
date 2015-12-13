## Building

* Descarga el código de fuente de `rqt_env` desde este repositorio a tu workspace 
```
username@username:$ cd /catkin_ws/src/
username@username:~/catkin_ws/src$ git clone git@github.com:hsarmiento/rqt_env.git
```
* En un terminal, ejecuta el comando `catkin_make` dentro de la carpeta principal de tu workspace

```
username@username:~/catkin_ws$ catkin_make
-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
-- ~~  traversing 1 packages in topological order:
-- ~~  - rqt_env
-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
-- +++ processing catkin package: 'rqt_env'
-- ==> add_subdirectory(rqt_env)
-- Configuring done
-- Generating done
-- Build files have been written to: /home/username/catkin_ws/build
####
#### Running command: "make -j4 -l4" in "/home/username/catkin_ws/build"
####
```

## Ejecución
* En un terminal ejecuta el siguiente comando:
```
username@username:$ rosrun rqt_env rqt_env 
```
* Si aparece el siguiente error: `PluginManager._load_plugin() could not load plugin "rqt_env/Env"`, ejecuta lo siguiente en un terminal:

```
$username@username:$ rm ~./config/ros.org/rqt_gui.ini
```

* (Opcional): también es posible ejecutar `rqt_env` directamente desde `rqt`
```
username@username:$ rqt
```
Luego ve al menú Plugins -> Visualization -> Enviorement Variables Configuration
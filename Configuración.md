## Graphical User Interface (GUI)

### Agregar nuevas columnas al listado de robots
Primero, debe ser modificada la estructura del archivo `EnvWidget.gui` que contiene un `XML` con toda la información de la GUI
```xml
<widget class="QWidget" name="tab_2">
    <attribute name="title">
     <string>Robots</string>
    </attribute>
    <widget class="QWidget" name="verticalLayoutWidget_2">
     <property name="geometry">
      <rect>
       <x>10</x>
       <y>10</y>
       <width>771</width>
       <height>381</height>
      </rect>
     </property>
     <layout class="QVBoxLayout" name="verticalLayout_2">
      <item>
       <widget class="QTreeWidget" name="env_robot_tree_widget">
        <attribute name="headerMinimumSectionSize">
         <number>100</number>
        </attribute>
        <column>
         <property name="text">
          <string>Alias</string>
         </property>
        </column>
        <column>
         <property name="text">
          <string>ROS_MASTER_URI</string>
         </property>
        </column>
        <column>
         <property name="text">
          <string>ROS_HOSTNAME</string>
         </property>
        </column>
        <column>
         <property name="text">
          <string>Status</string>
         </property>
        </column>
       </widget>
      </item>
     </layout>
    </widget>
```
La clase `EnvWidget` posee los nombres de las columnas a los cuales se les asignará los respectivos valores tal como se aprecia:

```python
_column_names_robot = ['alias','ROS_MASTER_URI','ROS_HOSTNAME','Status']
```

De forma adicional, la actualización de los valores se lleva a cabo en el `__init__` con llamada del método `self.refresh_env()`

```python
def refresh_env(self):
        self._xml_info = XmlInfo()
        self._xml_info.openXml()
        general_list = self._xml_info.getGeneralVariables()
        robots_list = self._xml_info.getRobots()
```

La clase `XmlInfo` por su parte es la encargada de leer los valores desde el XML, por lo que la carga de datos debe ser modificado además en el método `getRobots()` para obtener los campos correspondiente a visualizar.

```python
def getRobots(self):
		l = []
		for elem in self._root.iter(tag='robot'):
			if elem.attrib['deleted'] == '0':
				t = [elem.attrib['id'],None,None,elem.attrib['status']]  #agregados de esta forma para que se mantenga la misma posición en la GUI
				for node in elem.iterfind('variable'):  
					if node.attrib['name'] == 'ROS_MASTER_URI':  #busca los campos a ser mostrados en las columnas de la GUI
						t[1] = node.attrib['value']
					if node.attrib['name'] == 'ROS_HOSTNAME':
						t[2] = node.attrib['value']
				l.append(t)
		return l
```

### Estados de botones

En la clase `EnvWidget` así como en la clase `DialogRobot` es posible cambiar el estado de los botones para que se habiliten/inhabiliten según las operaciones que realice el usuario. Además, se recomienda encapsular estos botones en una función.

```python
def show_click_row(self):
        self.btnRemoveRos.setEnabled(True) #activa botón remove
        self.txtVariableRos.setEnabled(False) #activa input de texto para nombre de variable
        self.txtValueRos.setEnabled(True)
        item = self.env_ros_tree_widget.currentItem()
        self.txtVariableRos.setText(item.text(0))
        self.txtValueRos.setText(item.text(1)) #fija un valor para el campo de texto de valor de variable
        self.btnSaveRos.setEnabled(True)
```   


## Validación de variables

La clase `DialogRobot` posee diferentes validaciones que se ejecutan al agregar una nueva variable asociada a un robot. Para agregar nuevas, basta con crear nuevas funciones basándose en las existentes, como por ejemplo:

```python
def validate_ip(self,s):
	    a = s.split('.')
	    if len(a) != 4:
	        return False
	    for x in a:
	        if not x.isdigit():
	            return False
	        i = int(x)
	        if i < 0 or i > 255:
	            return False
	    return True
```
 
Luego, estas funciones deben ser incluidas en el método `click_btnSaveRobot`que permite guardar las variables en el `XML`:

```python
def click_btnSaveRobot(self):
		if self.txtVariableRobot.text() == 'ROS_MASTER_URI':
			parse = urlparse(self.txtValueRobot.text())
			if not self.validate_ip(parse.netloc.split(':')[0]):
				QMessageBox.information(self, 'ROS_MASTER_URI format',"ROS_MASTER_URI must have http://")
				return False
```

## Modificar ubicación y nombre de archivo bash adicional

Actualmente las variables configuradas en `rqt_env` son almacenadas en una archivo adicional llamado `.htbash`, el cual es almacenado en la carpeta `/home/username/`. Para modificar la ubicación y nombre de este archivo, la clase `EnvOs` posee diferentes métodos que contienen la dirección de este:

```python
def export_to_general_htbash(self,list_variables):
		cpath = os.path.dirname(os.path.abspath(sys.argv[0]))  #ubicación en /home/username
		cpath = '/'.join(cpath.split('/')[:3])+'/'
		f = open(cpath+".htbash","a") #nombre de archivo .htbash
		f.write('\n'+"#---variables ROS General------"+'\n')
		for item in list_variables:
			f.write("export "+item[0]+'='+item[1]+'\n')
		f.close()
```
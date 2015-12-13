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

## Estados de botones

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
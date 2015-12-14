## Widget Principal

### Diseño de interfaz
El diseño de la interfaz principal está elaborada sobre un archivo .ui ubicado en `/resource/EnvWidget.ui. En ella se describe mediante una estructura `.xml` la distribución de los diferentes elementos que componen el correspondiente widget.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ui version="4.0">
 <class>TopicWidget</class>
 <widget class="QWidget" name="TopicWidget">
  <property name="geometry">
   <rect>
    <x>0</x>
    <y>0</y>
    <width>854</width>
    <height>566</height>
   </rect>
  </property>
  <property name="windowTitle">
   <string>Rqt Environment Variables</string>
  </property>
  <widget class="QTabWidget" name="tabWidget">
   <property name="geometry">
    <rect>
     <x>20</x>
     <y>10</y>
     <width>801</width>
     <height>501</height>
    </rect>
   </property>
   <property name="currentIndex">
    <number>1</number>
   </property>
   <widget class="QWidget" name="tabRos">
    <attribute name="title">
     <string>ROS</string>
    </attribute>
    <widget class="QWidget" name="verticalLayoutWidget">
     <property name="geometry">
      <rect>
       <x>10</x>
       <y>10</y>
       <width>771</width>
       <height>321</height>
      </rect>
     </property>
     <layout class="QVBoxLayout" name="verticalLayout">
      <item>
       <widget class="QTreeWidget" name="env_ros_tree_widget">
        <column>
         <property name="text">
          <string>Variable</string>
         </property>
        </column>
        <column>
         <property name="text">
          <string>Value</string>
         </property>
        </column>
       </widget>
      </item>
     </layout>
    </widget>
    <widget class="QPushButton" name="btnRemoveRos">
     <property name="geometry">
      <rect>
       <x>420</x>
       <y>420</y>
       <width>91</width>
       <height>30</height>
      </rect>
     </property>
     <property name="text">
      <string>Remove</string>
     </property>
    </widget>
    <widget class="QPushButton" name="btnSaveRos">
     <property name="geometry">
      <rect>
       <x>610</x>
       <y>420</y>
       <width>81</width>
       <height>30</height>
      </rect>
     </property>
     <property name="text">
      <string>Save</string>
     </property>
    </widget>
    <widget class="QPushButton" name="btnNewRos">
     <property name="geometry">
      <rect>
       <x>520</x>
       <y>420</y>
       <width>81</width>
       <height>30</height>
      </rect>
     </property>
     <property name="text">
      <string>New</string>
     </property>
    </widget>
    <widget class="QLineEdit" name="txtVariableRos">
     <property name="geometry">
      <rect>
       <x>90</x>
       <y>340</y>
       <width>341</width>
       <height>30</height>
      </rect>
     </property>
    </widget>
    <widget class="QLineEdit" name="txtValueRos">
     <property name="geometry">
      <rect>
       <x>90</x>
       <y>370</y>
       <width>341</width>
       <height>30</height>
      </rect>
     </property>
    </widget>
    <widget class="QLabel" name="label">
     <property name="geometry">
      <rect>
       <x>10</x>
       <y>350</y>
       <width>75</width>
       <height>20</height>
      </rect>
     </property>
     <property name="text">
      <string>Variable</string>
     </property>
    </widget>
    <widget class="QLabel" name="label_2">
     <property name="geometry">
      <rect>
       <x>10</x>
       <y>380</y>
       <width>75</width>
       <height>20</height>
      </rect>
     </property>
     <property name="text">
      <string>Value</string>
     </property>
    </widget>
    <widget class="QPushButton" name="btnCancelRos">
     <property name="geometry">
      <rect>
       <x>700</x>
       <y>420</y>
       <width>81</width>
       <height>30</height>
      </rect>
     </property>
     <property name="text">
      <string>Cancel</string>
     </property>
    </widget>
   </widget>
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
    <widget class="QPushButton" name="btnAddRobot">
     <property name="geometry">
      <rect>
       <x>520</x>
       <y>420</y>
       <width>81</width>
       <height>30</height>
      </rect>
     </property>
     <property name="text">
      <string>Add</string>
     </property>
    </widget>
    <widget class="QPushButton" name="btnDetailsRobot">
     <property name="geometry">
      <rect>
       <x>610</x>
       <y>420</y>
       <width>81</width>
       <height>30</height>
      </rect>
     </property>
     <property name="text">
      <string>Details</string>
     </property>
    </widget>
    <widget class="QPushButton" name="btnRemoveRobot">
     <property name="geometry">
      <rect>
       <x>417</x>
       <y>420</y>
       <width>91</width>
       <height>30</height>
      </rect>
     </property>
     <property name="text">
      <string>Remove</string>
     </property>
    </widget>
    <widget class="QPushButton" name="btnCancelRobot">
     <property name="geometry">
      <rect>
       <x>700</x>
       <y>420</y>
       <width>81</width>
       <height>30</height>
      </rect>
     </property>
     <property name="text">
      <string>Cancel</string>
     </property>
    </widget>
   </widget>
  </widget>
  <widget class="QPushButton" name="btnApply">
   <property name="geometry">
    <rect>
     <x>740</x>
     <y>530</y>
     <width>81</width>
     <height>30</height>
    </rect>
   </property>
   <property name="text">
    <string>Apply</string>
   </property>
  </widget>
  <widget class="QLabel" name="lblmsg">
   <property name="geometry">
    <rect>
     <x>200</x>
     <y>530</y>
     <width>411</width>
     <height>20</height>
    </rect>
   </property>
   <property name="text">
    <string/>
   </property>
  </widget>
 </widget>
 <resources/>
 <connections/>
</ui>
```


Cabe mencionar que el diseño de estos widget se efectuaron con la herramiento QtDesigner, el cual permite elaborar ventanas mediante la acción de Drag and Drop, para luego simplemente exportar al archivo `.ui`


### Carga de datos
Como ejemplo (y de manera similar al widget principal) se expone la carga de datos desde el `.xml` al dialog de robot. Para ello, el archivo ubicado en `/src/rqt_env/env_dialog_robot.py` mantiene la clase `DialogRobot` que almacena una serie de métodos que permiten las interacciones con este elemento. Por ello, el método `refresh_variables()` realiza esta acción cargando los datos del `.xml` haciendo uso de la clase `DialogXMl`

```python
def refresh_variables(self):
	    xml_dialog = DialogXml()
	    xml_dialog.openXml()
	    robot_variables = xml_dialog.getRobotVariables(self._alias)
	    new_topics = {}
	    for variable_name, variable_value in robot_variables:
	        if variable_name not in self._variables or \
	           self._variables[variable_name]['variable'] != variable_value:
	            message_instance = None
	            variable_item = self._recursive_create_widget_items(self.treeWidgetRobot, variable_name, variable_value, message_instance)
	        else:
	            new_topics[variable_name] = self._topics[variable_name]
	            del self._topics[variable_name]
```
De manera adicional, se agrega el método `_recursive_create_widget_items` el cual instancia al objeto `TreeWidgetItem` para insertar cada variable y valor en las columnas correspondientes.

```python
def _recursive_create_widget_items(self, parent, variable_name, variable_value, message):
	    item = TreeWidgetItem(variable_name, parent)
	    item.setText(self._column_index['variable'], variable_name)
	    item.setText(self._column_index['value'], variable_value) 
	    return item
```

### Almacenamiento de datos
Para efectuar esta tarea, se consideran 2 casos distintos. Uno para el caso de las variables generales de ROS y otro para la inclusión de las configuraciones independientes de cada robot. Por un lado, la clase `XmlInfo` mantiene los métodos para las variables generales y `DialogXml` para los robots. 

En ambos, existen métodos similares que permiten la inclusión al final de las respectivas etiquetas y a su vez, entregando un formato más ordenado del `.xml` procesado, tal como se aprecia a continuación:

```python
def add_variable_general(self,variable,value):
		self.openXml()
		for child in self._root:
			if child.tag == "general":
					new_element = ET.Element('variable',{'name':variable,'value':value,'deleted':'0'})
					child.append(new_element)
		cpath = os.path.join(self.rp.get_path('rqt_env'),'resource','env.xml') 
		ET.ElementTree(self._root).write(cpath)
		xml = minidom.parse(cpath)
		pretty_xml_as_string = xml.toprettyxml()
		f = open(cpath,'w')
		f.write(pretty_xml_as_string)
		f.close()
```
## Dialog Robot

El dialog que permite agregar o editar las configuraciones de un robot posee una estructura similar que también tiene los elementos y datos que ésta contendrá. Este archivo se encuentra en `/resource/NewRobotDialog.ui`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ui version="4.0">
 <class>Dialog</class>
 <widget class="QDialog" name="Dialog">
  <property name="windowModality">
   <enum>Qt::NonModal</enum>
  </property>
  <property name="enabled">
   <bool>true</bool>
  </property>
  <property name="geometry">
   <rect>
    <x>0</x>
    <y>0</y>
    <width>573</width>
    <height>435</height>
   </rect>
  </property>
  <property name="windowTitle">
   <string>New Robot</string>
  </property>
  <widget class="QWidget" name="verticalLayoutWidget">
   <property name="geometry">
    <rect>
     <x>20</x>
     <y>70</y>
     <width>521</width>
     <height>251</height>
    </rect>
   </property>
   <layout class="QVBoxLayout" name="verticalLayout">
    <item>
     <widget class="QTreeWidget" name="treeWidgetRobot">
      <column>
       <property name="text">
        <string>Variable</string>
       </property>
      </column>
      <column>
       <property name="text">
        <string>Value</string>
       </property>
      </column>
     </widget>
    </item>
   </layout>
  </widget>
  <widget class="QLineEdit" name="txtValueRobot">
   <property name="geometry">
    <rect>
     <x>120</x>
     <y>360</y>
     <width>341</width>
     <height>30</height>
    </rect>
   </property>
  </widget>
  <widget class="QLineEdit" name="txtVariableRobot">
   <property name="geometry">
    <rect>
     <x>120</x>
     <y>330</y>
     <width>341</width>
     <height>30</height>
    </rect>
   </property>
  </widget>
  <widget class="QLabel" name="label">
   <property name="geometry">
    <rect>
     <x>40</x>
     <y>340</y>
     <width>75</width>
     <height>20</height>
    </rect>
   </property>
   <property name="text">
    <string>Variable</string>
   </property>
  </widget>
  <widget class="QLabel" name="label_2">
   <property name="geometry">
    <rect>
     <x>40</x>
     <y>370</y>
     <width>75</width>
     <height>20</height>
    </rect>
   </property>
   <property name="text">
    <string>Value</string>
   </property>
  </widget>
  <widget class="QPushButton" name="btnRemoveRobot">
   <property name="geometry">
    <rect>
     <x>200</x>
     <y>400</y>
     <width>91</width>
     <height>30</height>
    </rect>
   </property>
   <property name="text">
    <string>Remove</string>
   </property>
  </widget>
  <widget class="QPushButton" name="btnSaveRobot">
   <property name="geometry">
    <rect>
     <x>390</x>
     <y>400</y>
     <width>81</width>
     <height>30</height>
    </rect>
   </property>
   <property name="text">
    <string>Save</string>
   </property>
  </widget>
  <widget class="QPushButton" name="btnAddRobot">
   <property name="geometry">
    <rect>
     <x>300</x>
     <y>400</y>
     <width>81</width>
     <height>30</height>
    </rect>
   </property>
   <property name="text">
    <string>Add</string>
   </property>
  </widget>
  <widget class="QLineEdit" name="txtAlias">
   <property name="geometry">
    <rect>
     <x>80</x>
     <y>30</y>
     <width>341</width>
     <height>30</height>
    </rect>
   </property>
  </widget>
  <widget class="QLabel" name="label_3">
   <property name="geometry">
    <rect>
     <x>20</x>
     <y>30</y>
     <width>51</width>
     <height>20</height>
    </rect>
   </property>
   <property name="text">
    <string>Alias</string>
   </property>
  </widget>
  <widget class="QPushButton" name="btnCancelRobot">
   <property name="geometry">
    <rect>
     <x>480</x>
     <y>400</y>
     <width>81</width>
     <height>30</height>
    </rect>
   </property>
   <property name="text">
    <string>Cancel</string>
   </property>
  </widget>
 </widget>
 <resources/>
 <connections/>
</ui>
```
## Almacenamiento de datos
Mediante el método `add_variable_robot` se realizar el almacenamiento de las variables de los robots, para ello primero se identifica el nodo padre `robots` que agrupa a todo los robots, posteriormente se identifica a los robots propiamente dicha con el tag `robot` quien tiene las variables y sus respectivos valores. 
```python
def add_variable_robot(self,alias,variable,value):
		self.openXml()
		is_new = True
		for elem in self._root.iter(tag='robot'):
			if elem.attrib['id'] == alias:
				new_element = ET.Element('variable',{'name':variable,'value':value,'deleted':'0'})
				elem.append(new_element)
				is_new = False
		if is_new:		
			for child in self._root:
				if child.tag == "robots":
						new_element = ET.Element('robot',{'id':alias,'status':'1','deleted':'0'})
						subElem = ET.SubElement(new_element, "variable", {'deleted':'0','name':variable,'value':value})
						#ET.dump(new_element)
						child.append(new_element)
		cpath = os.path.join(self.rp.get_path('rqt_env'),'resource','env.xml') 
		ET.ElementTree(self._root).write(cpath)
		xml = minidom.parse(cpath)
		pretty_xml_as_string = xml.toprettyxml()
		f = open(cpath,'w')
		f.write(pretty_xml_as_string)
		f.close()
```
## Exportación XML a htbash
Mediante este método se exporta los valores del archivo `XML ` al archivo `.htbash`, para ello se recibe la lista de variables a exportar y luego se procede a escribir el archivo `.htbash`.
```python
def export_to_general_htbash(self,list_variables):
		cpath = os.path.dirname(os.path.abspath(sys.argv[0]))
		cpath = '/'.join(cpath.split('/')[:3])+'/'
		# f = open(self.cpathtest,"a")  #uncomment for testing
		f = open(cpath+".htbash","a") #comment for testing
		f.write('\n'+"#---variables ROS General------"+'\n')
		for item in list_variables:
			f.write("export "+item[0]+'='+item[1]+'\n')
		f.close()
```
### Unset de variables
Mediante este método  se realiza el `Unset` de las variables de entorno eliminadas del archivo XML, para ello se recibe la lista de las variables eliminadas.
```python
def unset_to_htbash(self,list_variables = []):
		cpath = os.path.dirname(os.path.abspath(sys.argv[0]))  #comment for testing
		cpath = '/'.join(cpath.split('/')[:3])+'/'  #comment for testing
	        f=open(cpath+".htbash","w") #comment for testing
		for item in set(list_variables):
			f.write("unset "+item+'\n')
		f.close()
```
### Export de variables
```python
def export_to_robot_htbash(self,list_variables,alias):
		cpath = os.path.dirname(os.path.abspath(sys.argv[0]))
		cpath = '/'.join(cpath.split('/')[:3])+'/'
		f = open(cpath+".htbash","a") #comment for testing
		f.write('\n'+"#---variables Robot for "+alias+ " ----------"+'\n')
		for item in list_variables:
			f.write("export "+item[0]+'='+item[1]+'\n')
		f.close()
```
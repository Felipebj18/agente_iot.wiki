# Documentación Códigos 

En esta sección, se proporciona una descripción general de los programas empleados en la construcción de la arquitectura propuesta. A continuación, se presenta el nombre de cada programa, una breve descripción y una explicación general de sus funciones en el contexto de la arquitectura propuesta. Todo esto para proporcionar información más específica y detallada, proporcionando instrucciones detalladas sobre el uso, configuración y personalización de cada programa.



### [main.py](https://github.com/Felipebj18/agente_iot/blob/main/main.py)
Este código organiza y ejecuta múltiples hilos para realizar las tareas de recolección, asegurando una ejecución continua y concurrente de las operaciones. 
* Se importan los módulos **time, threading, fronius, froniusDataManager, enphaseManager, InsertFacts, y json. **

* La función **openJson(fileName)** abre y carga un archivo JSON especificado por **fileName** y devuelve los datos contenidos en el archivo JSON. 

* **intervalo_consulta** establece el intervalo de tiempo (en segundos) entre cada consulta de datos. En este caso, se fija en 30 segundos **(intervalo_consulta = 30).**

* Las funciones de configuración de hilos (**setupThread, setupThreadEnphase, setupThreadInsertFacts**) configuran hilos para realizar tareas específicas de manera continua en un intervalo dado. 

* La función **setupThread** recibe una función **getDataFunction** y una URL como argumentos, y realiza llamadas a esta función en un bucle, seguido de un tiempo de espera (**time.sleep(intervalo_consulta**)). 

* La función **setupThreadEnphase** realiza una tarea similar, pero para la función **getDataFunction** asociada con el Enphase Device.  

* La función **setupThreadInsertFacts** está diseñada para llamar a la función **insertIntoDwh** del módulo **InsertFacts** en un bucle con un intervalo de espera. 

* Las funciones (**urls_fronius** y **urls_fronius_data_manager**) abren archivos JSON que contienen las URL necesarias para la obtención de datos de dispositivos Fronius y Fronius Data Manager. 

* La función **threading.Thread** configura varios hilos para realizar la recolección de datos de Fronius Devices, Fronius Data Manager, Enphase Devices y la inserción de hechos en el DWH. 

* La función **(thread.start())** inicia los hilos. 

* Y la función **(thread.join())** espera a que todos los hilos finalicen. Este bloque **join** bloqueará la ejecución del programa principal hasta que todos los hilos hayan completado su ejecución. 

 


### [InsertFacts.py](https://github.com/Felipebj18/agente_iot/blob/main/InsertFacts.py)

Este código se enfoca en la manipulación de datos provenientes de la base de datos, realiza los cálculos para generar los indicadores previamente mencionados y finalmente inserta esos indicadores y detalles adicionales en una tabla en la misma base de datos. 

* La función **connect_to_database** establece una conexión a la base de datos PostgreSQL utilizando los parámetros suministrados. 

* La función **get_last_dim_enphase_record** recupera el registro más reciente de la tabla llamada **dim_enphase**. 

* La función **get_last_dim_froniusdatamanager_record** obtiene el registro más reciente de la tabla llamada **dim_froniusdatamanager**. 

* La función **get_last_dim_froniusdevice_records** recupera múltiples registros de latabla llamada **dim_froniusdevice**. 

* La función **calculateFdInd** calcula los indicadores de Fronius Device a partir de los registros de la tabla **dim_froniusdevice**. 

* La función **calculateEInd** realiza cálculos para generar los indicadores de Enphase Device a partir del registro de la tabla **dim_enphase**. 

* La función **InsertIntoDwh** accede a la base de datos utilizando la conexión establecida previamente, calcula indicadores adicionales, organiza datos de manera más específica, asignando variables a diferentes campos y valores de los registros obtenidos y lleva a cabo la inserción de datos en la tabla **facts_ssfv**. 

 

### [dwInsertions.py](https://github.com/Felipebj18/agente_iot/blob/main/dwInsertions.py)

Esta clase dw_insertions proporciona métodos para insertar datos relacionados con los dispositivos Fronius, Enphase y Fronius Data Manager en la base de datos PostgreSQL. 

* **constructor (__init__)** Inicializa la clase con los parámetros de la base de datos (**db_params**) y establece la conexión a la base de datos llamando a la función **connect_to_database**. 

* La función **connect_to_database(self)** establece la conexión a la base de datos PostgreSQL utilizando los parámetros proporcionados en el método **(self.db_params)**. 

* La función **insert_fronius(self, data)** inserta datos en la tabla **DIM_FroniusDevice** de la base de datos, recibe un diccionario de datos (**data**) relacionados con los dispositivos Fronius e itera sobre el diccionario y ejecuta una consulta SQL de inserción para cada dispositivo. 

* La función **insert_enphase(self, data)**, inserta datos en la tabla **DIM_Enphase** de la base de datos, recibe un diccionario de datos (**data**) relacionados con dispositivos Enphase e itera sobre el diccionario y ejecuta una consulta SQL de inserción para cada dispositivo. 

* La función **insert_froniusdm(self, data)** inserta datos en la tabla **DIM_FroniusDataManager** de la base de datos, recibe un diccionario de datos (**data**) relacionados con dispositivos Fronius Data Manager, e itera sobre el diccionario y ejecuta una consulta SQL de inserción para cada dispositivo. 

* La función **close_connection(self)** cierra la conexión a la base de datos si existe. 

 

### [enphaseManager.py](https://github.com/Felipebj18/agente_iot/blob/main/enphaseManager.py)
Este código automatiza la extracción de datos de la plataforma web enphaseenergy, procesa y organiza estos datos, y luego los utiliza para actualizar una entidad en Orion y almacenarlos en la base de datos PostgreSQL. 

* Importa las bibliotecas necesarias, como **webdriver** de Selenium, y define las credenciales de inicio de sesión, URL de inicio de sesión y opciones para ejecutar Firefox en modo **headless**. 

* La función **scroll_to_element(driver, element)** define una función para desplazarse hasta que un elemento sea visible en la página. 

* Configura el navegador Firefox en modo **headless** y maximiza la ventana. 

* Utiliza Selenium para navegar a la página de inicio de sesión, ingresar las credenciales y hacer clic en el botón de inicio de sesión. 

* Obtiene datos como la energía total, la energía del día y la potencia generada por microinversores desde la página web de Enphase. 

* Utiliza Selenium para iterar sobre las filas de una tabla que contiene información sobre microinversores. 

* La función **microInvertersData** crea un diccionario que mapea el número de serie de los microinversores a la potencia generada por cada uno. 

* La función **createPostJSON** construye un JSON que contiene información sobre la energía del día, la energía total, la potencia generada y la potencia de cada microinversor. 

* La función **actualizarEntidad** utiliza la biblioteca requests para realizar una solicitud PATCH a una entidad en el servicio Orion Context Broker, actualizando los datos con el JSON construido anteriormente. También inserta los datos en una base de datos PostgreSQL utilizando la clase **dw_insertions**. 

 

### [fronius.py](https://github.com/Felipebj18/agente_iot/blob/main/fronius.py)

Este código obtiene datos de dispositivos Fronius desde URLs específicas, procesa y transforma estos datos, y luego actualiza una entidad en Orion (OCB). Además, realiza inserciones de datos en la base de datos PostgreSQL. 

* La función **getData(urls)** realiza solicitudes HTTP GET a las URLs especificadas en el diccionario **urls**. Si la solicitud es exitosa (código de estado 200), extrae datos específicos de dispositivos Fronius y llama a la función **crearPostJSON** para procesar y enviar estos datos. 

* La función **extrerDatosFronisDevices(json_froniusDevice, url)** extrae información específica de dispositivos Fronius del JSON recibido como respuesta de la solicitud HTTP. Luego construye un nuevo diccionario (**data_final**) con datos seleccionados para su posterior procesamiento, y llama a la función **crearPostJSON** con los datos procesados y la URL original. 

* La función **crearPostJSON(data_final, url)** construye un nuevo JSON (**post_json**) a partir de los datos procesados, transforma la URL original mediante la función **transform_url** y llama a la función **actualizarEntidad** para realizar una solicitud PATCH al Orion Context Broker (OCB) y actualizar la entidad correspondiente. 

* La función **transform_url(url, deviceId) **transforma la URL original para adaptarla a un formato específico esperado por el OCB, extrae el ID del dispositivo original de la URL y reemplaza este ID con uno nuevo basado en la IP y el ID del dispositivo Fronius y devuelve la nueva URL transformada. 

* La función **actualizarEntidad(url, json_data)** realiza una solicitud PATCH al OCB utilizando la URL transformada y el JSON de datos e inserta datos en labase de datos PostgreSQL utilizando la clase **dw_insertions**. 

 

### [froniusDataManager.py](https://github.com/Felipebj18/agente_iot/blob/main/froniusDataManager.py)

Este código obtiene datos del Fronius Data Manager desde URLs específicas, procesa y transforma estos datos, y luego actualiza una entidad Orion (OCB). También realiza inserciones de datos en la base de datos PostgreSQL. 

* La función **getData(urls)** realiza solicitudes HTTP GET a las URLs especificadas en el diccionario **urls**. Si la solicitud es exitosa (código de estado 200), extrae datos de Fronius Data Manager utilizando la función **extraerDatosFroniusDataManager**. En caso de un error en la solicitud, imprime el código de estado. 

* La función **metodo_patch(datos)** realiza una solicitud PATCH al Orion Context Broker (OCB) para actualizar una entidad específica con los datos proporcionados. Utiliza la clase **dw_insertions** para insertar los datos en la base de datos PostgreSQL y devuelve un mensaje indicando el resultado de la solicitud PATCH. 

* La función **extraerDatosFroniusDataManager(json_froniusDM) **extrae datos específicos del Fronius Data Manager del JSON recibido como respuesta de la solicitud HTTP. Construye un nuevo diccionario (**data_final**) con los datos seleccionados para su posterior procesamiento y actualización mediante la función **metodo_patch**. Devuelve el diccionario **data_final**. 

 

### [getJson.py](https://github.com/Felipebj18/agente_iot/blob/main/getJson.py)

Este código proporciona funciones para realizar solicitudes HTTP GET a las URLs especificadas, obtener datos JSON de esas URLs y cargar estos datos en un formato estructurado. 

* La función **get_json_from_url(url)** realiza una solicitud HTTP GET a la URL proporcionada. Si la solicitud es exitosa (código de estado 200), convierte la respuesta JSON en un diccionario de Python y lo devuelve. 

* La función **load_data(urls)** abre y lee un archivo JSON que contiene un diccionario de URLs, donde cada entrada tiene una identificación **(url_id)** y una URL asociada. Itera sobre las entradas del diccionario y utiliza la función **get_json_from_url **para obtener datos JSON de cada URL. Para cada conjunto de datos JSON obtenido, crea un nuevo diccionario **(result_dict)** donde las claves son las claves originales del JSON y los valores son los valores correspondientes. Elimina la clave 'id' del diccionario resultante y usa su valor como clave principal en un nuevo diccionario (**final_dict**). Devuelve el diccionario final, donde las claves son los valores originales de la clave **id** y los valores son diccionarios con los datos obtenidos de las URLs. 

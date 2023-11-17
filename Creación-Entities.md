# Creación de Entities para Microinversores en Orion Context Broker (OCB)
En el contexto del Sistema de Monitorización para el Sistema Solar Fotovoltaico, las _entities_ desempeñan un papel esencial en Orion Context Broker (OCB). Las _entities_ son representaciones digitales de objetos físicos o conceptos en el mundo real. En nuestro contexto, cada microinversor está asociado con una _entity_ que encapsula sus características y variables relevantes. La información clave, como el id, tipo de dispositivo y las variables que lee el sensor, se almacenan en estas _entities_, permitiéndonos monitorizar y gestionar cada componente de manera individualizada.

Para crear una nueva _entity_ en Orion, utilizamos un request POST. En el contexto de las solicitudes HTTP, un request POST permite enviar datos al servidor para su procesamiento. En nuestro caso, este request POST se dirige a la URL del servidor Orion, específicamente a [ip_servidor]:1026/v2/entities.

Para simplificar y facilitar este proceso, empleamos Postman. Postman es una plataforma de colaboración para el desarrollo de APIs que permite diseñar, compartir, probar y documentar las APIs de manera eficiente. Con Postman, podemos configurar y enviar fácilmente solicitudes POST a Orion, proporcionando la información necesaria para la creación de nuevas _entities_ de microinversores.

### Creación de Entities en el Sistema Solar Fotovoltaico

1. **Endpoint para Crear Entidades:** Utiliza la URL del servidor Fiware Orion junto con el endpoint 1026/v2/entities para crear una entidad. POST http://[ip_servidor]:1026/v2/entities  

2. **Estructura JSON para Crear Entidades:** Aquí hay un ejemplo de cómo estructurar la trama JSON para crear una entidad llamada "EjemploEntidad". 

### JSON:   
 
    { 
        "id": "[NombreEntidad]", 
        "type": "[TipoDeEntidad]", 
        "[TuAtributo]": { 
            "type": "[TipoDeVariable]",
            "value": [valor_aleatorio] 
        }, 
        "[TuAtributo2]": { 
            "type": "[TipoDeVariable]",
            "value": [valor_aleatorio] 
        }
    } 


Asegúrate de reemplazar todas las variables que aparecen entre [ ] y **NO** modificar ninguna otra variable. Aquí estan las que debes reemplazar:
* **[NombreEntidad]**: Escribe el nombre de la entidad/sensor. Por ejemplo: FroniusB18_2

* **[TipoDeEntidad]**: Tipo de entidad (dispositivo) de la entidad que vas a crear. Por ejemplo: Fronius

* [**TuAtributoX]**: La/s variable/s o atributos de los dispositivos. Por ejemplo: Frequency, PAC, IAC (asegúrense que sean las mismas variables creadas en las entidades).

* **[TipoDeVariable]**: El tipo de variable que es el atributo (string, bool, number). Por ejemplo: Number

* **[valor_aleatorio]**: Se asigna un valor aleatorio a la variable, únicamente para crear la estructura
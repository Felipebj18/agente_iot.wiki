# Subscriptions  en Fiware Orion
Una _subscription_ en Orion es un mecanismo que te permite recibir notificaciones cuando eventos específicos ocurran en el sistema. Estos eventos pueden ser cambios en el estado de una _entity_ específica o ajustes en un conjunto específico de atributos.

Al crear una _subscription_, se definen _entities_ y condiciones de observación. Cuando estas condiciones se cumplen (por ejemplo, un cambio en un atributo específico de una _entity_), Fiware Orion notifica a las aplicaciones o sistemas suscritos.

Las notificaciones pueden ser enviadas a través de diferentes medios, como HTTP, MQTT o incluso correo electrónico, dependiendo de cómo se configure la suscripción.

### Integración de Suscripciones en el Sistema Solar Fotovoltaico
En nuestro sistema, las suscripciones desempeñan un papel crucial al mantener a los usuarios informados sobre cambios importantes. A continuación, le proporcionaremos detalles sobre cómo configurar y gestionar suscripciones para adaptarlas a sus necesidades específicas:

Para crear una nueva _subscription_ en Orion, utilizamos un request POST. En el contexto de las solicitudes HTTP, un request POST permite enviar datos al servidor para su procesamiento. En nuestro caso, este request POST se dirige a la URL del servidor Orion, específicamente a [ip_servidor]:1026/v2/subscriptions

Para simplificar y facilitar este proceso, empleamos Postman. Postman es una plataforma de colaboración para el desarrollo de APIs que permite diseñar, compartir, probar y documentar las APIs de manera eficiente. Con Postman, podemos configurar y enviar fácilmente solicitudes POST a Orion, proporcionando la información necesaria para la creación de nuevas entities de microinversores.

### Paso a paso creación suscripciones:

1. **Endpoint para Crear Suscripciones:** Utiliza la URL del servidor Fiware Orion junto con el endpoint 1026/v2/subscriptions para crear una suscripción. `POST http://[ip_servidor]:1026/v2/subscriptions`

2. **Estructura JSON para Crear Suscripciones:** Aquí hay un ejemplo de cómo estructurar la trama JSON para crear una suscripción que monitorea cambios en la entidad "EjemploEntidad". 

## JSON:
    
    {
        "description": "[Descripción de la creación de suscripción]", 
        "subject": { 
            "entities": [ 
                { 
                    "id": "[EjemploEntidad]", 
                    "type": "[TuTipoDeEntidad]" 
                } 
            ], 
            "condition": { 
                "attrs": "[TuAtributo]", 
                         "[TuAtributo2]",
                         "[TuAtributo3]"
            } 
        }, 
        "notification": { 
            "http": { 
                "url": "http://tu_url_de_notificacion" 
            }, 
            "attrs": ["TuAtributo"] 
        } 
    } 


Asegúrate de reemplazar "EjemploEntidad", "TuTipoDeEntidad", "TuAtributo" y "tu_url_de_notificacion" con los valores específicos de tu entidad y suscripción. 
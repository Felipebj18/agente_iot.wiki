# Despliegue de la Aplicación

Siga estos pasos para desplegar el Agente IoT:

1. Clone el repositorio: `git clone https://github.com/Felipebj18/agente_iot.git`
2. Navegue al directorio del proyecto: `cd Agente-IoT`
3. Instale las dependencias: `pip install -r requirements.txt`
4. Asegúrese de tener instalados **docker** y **docker-compose**, luego, ejecute el comando `docker-compose up`
5. Levante el agente ejecutando el comando: `python agente_iot.py`
6. Ingrese a la url `http://localhost:3000` para acceder al servicio de Grafana, en el cuál podrá crear los tableros y páneles que requiera

La aplicación **agente iot** se ejecutará directamente en la terminal y estará lista para su uso.

_Nota: La aplicación Agente IoT no se conteneriza, ya que no es un servicio web y se trata de una aplicación que se ejecuta en la terminal o consola._
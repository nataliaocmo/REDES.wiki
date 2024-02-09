Red y comunicación de datos del servicio de streaming Netflix 
> # Tabla de contenidos
- 1. Introducción
     - Contexto
     - Problemática
- 2. Herramientas 
- 3. Metodología
     - a. Selección de dispositivos
     - b. Conexión de los dispositivos 
- 4. Retos 
# Introducción
### contexto:
Anita y su familia quieren adquirir el servicio de Streaming Netflix para poder conectarse desde sus dispositivos móviles y computadores en su casa.
### Problemática:
Para poder cumplir con la necesidad de la familia de anita, es necesario diseñar una red de comunicación de datos que permita conectar la casa de Anita con el servidor de Netflix encargado de proporcionar el servicio.
# Herramientas:
Para poder diseñar la red, se utilizó el Software Cisco Packet Tracer, el cual permite simular conexiones alámbricas e inalámbricas que se encuentran en la vida cotidiana. 
# Metodología
### Selección de Topologías
En primer lugar se diseñó una Topología en forma de estrella para la casa de Anita, puesto que, tenemos varios dispositivos electrónicos conectados a un único Router, esto permite que se distribuya la información a cada uno de los dispositivos, y al no haber un Switch, no se podrán comunicar entre si, con el objetivo de evitar los errores en la comunicación de datos.

En la casa de Anita, se utilizó un Router inalámbrico, un Modem y cuatros dispositivos, dentro de los cuales se encuentran una laptop, un Smarthphone, una Tablet y un PC. Los primeros tres conectados inalámbricamente y el ultimo por medio de un cable de cobre.

En el centro de servicio Netflix, encontramos un Router, un Switch y dos servidores. Un servidor Web y otro DNS, que cumple el objetivo de proporcionar el servicio.
# Retos
En la conexión de los Routers a la nube del internet es muy importante tener en cuenta los números IP que con los que se identifican los dispositivos, servidores y Routers. Ya que no escribirlos de la manera correcta puede representar un errror más adelante cuando se hagan las pruebas de ping o de conexión entre los dispositivos y servidores.


 



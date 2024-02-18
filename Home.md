# Red y Comunicación de Datos para el Servicio de Streaming Netflix

## Tabla de Contenidos
- 1. Introducción
     - Contexto
     - Problemática
- 2. Herramientas 
- 3. Metodología
     - a. Selección de Topologías
     - b. Conexión de Dispositivos 
- 4. Retos
- 5. Referencias de apoyo

## Introducción
### Contexto:
Anita y su familia buscan adquirir el servicio de streaming Netflix para conectarse desde diversos dispositivos en su hogar, incluyendo computadoras y dispositivos móviles.
### Problemática:
Para satisfacer las necesidades de la familia de Anita, es esencial diseñar una red de comunicación de datos que permita la conexión de la casa con los servidores de Netflix encargados de proporcionar el servicio.

## Herramientas:
Se utilizó el software Cisco Packet Tracer para diseñar y simular conexiones alámbricas e inalámbricas presentes en la vida cotidiana.

## Metodología
### Selección de Topologías
En la casa de Anita, se optó por una topología en forma de estrella. Esta elección se basa en la presencia de varios dispositivos electrónicos conectados a un único router, distribuyendo la información a cada dispositivo. La ausencia de un switch impide la comunicación directa entre los dispositivos, evitando posibles errores en la transmisión de datos.

Se implementaron un router inalámbrico, un módem y cuatro dispositivos (laptop, smartphone, tablet y PC). Los primeros tres se conectaron de manera inalámbrica, mientras que el último se conectó mediante un cable de cobre.

En el centro de servicio de Netflix, se empleó un router, un switch y dos servidores: uno web y otro DNS, cumpliendo con el objetivo de proporcionar el servicio.

## Retos
Al conectar los routers a la nube de internet, es crucial tener en cuenta los números IP que identifican dispositivos, servidores y routers. Errores en la escritura de estos números pueden causar problemas durante las pruebas de ping o de conexión entre dispositivos y servidores. La precisión en la configuración de los IPs es esencial para garantizar una conexión estable y sin inconvenientes.


## Referencias de apoyo
Para poder guiarnos y encontrar la solución a múltiples de nuestros problemas tuvimos que recurrir a recursos que nos permitieran solucionar nuestras problemáticas, algunos de esos recursos vendrían siendo los siguientes: 

Error codes appendix. (2015, 20 marzo). Cisco. https://www.cisco.com/c/en/us/td/docs/net_mgmt/converged_network_solutions_center_subscriber_provisioning/2-0/user/guide/app_err.html

Chirag Bhalodia. (2023, 9 abril). VLAN configuration step by step | How to configure VLAN | VLAN | VLAN configure in packet tracer [Vídeo]. YouTube. https://www.youtube.com/watch?v=kOLeiXpA-5I

 



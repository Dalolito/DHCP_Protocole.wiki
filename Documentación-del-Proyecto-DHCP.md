# PROYECTO DHCP: IMPLEMENTACION DE SERVIDOR Y CLIENTE

## INTRODUCCION:

Este proyecto tiene como objetivo implementar un servidor DHCP en C capaz de asignar direcciones IP a los clientes que soliciten configuraciones de red. El cliente se encarga de solicitar una dirección IP al servidor usando el protocolo DHCP. La solución se desarrolla utilizando la API de Berkeley Sockets para la comunicación en red, y soporta funcionalidades clave del protocolo DHCP, como la asignación dinámica de IPs, gestión de concesiones (lease), y liberación de direcciones.

## DESARROLLO:

### Servidor DHCP

El servidor DHCP está implementado en C y sigue el proceso básico de asignación dinámica de IPs a clientes conectados a la red. El servidor cuenta con un pool de direcciones IP, el cual se inicializa con un rango previamente seleccionado. Estas IPs se asignan dinámicamente a los clientes que lo solicitan. Además, el servidor está diseñado para manejar múltiples clientes simultáneamente, permitiendo atender diversas conexiones en paralelo.

### Funcionalidades principales del servidor:

- Asignación dinámica de direcciones IP dentro de un rango configurado.
- Manejo de solicitudes DHCP como DHCPDISCOVER, DHCPREQUEST y DHCPRELEASE.
- Envío de opciones de red básicas: máscara de subred, puerta de enlace predeterminada, DNS y nombre de dominio.

### Cliente DHCP:

El cliente DHCP también está desarrollado en C y se conecta al servidor para solicitar una dirección IP. El proceso incluye varias etapas:

- Solicitud de IP (DHCPDISCOVER): El cliente envía una solicitud al servidor para obtener una dirección IP.
- Recepción de la IP (DHCPOFFER): El servidor responde al cliente con una oferta que incluye la dirección IP junto con configuraciones adicionales de red.
- Confirmación de la IP (DHCPREQUEST): El cliente envía un mensaje de confirmación aceptando la IP ofrecida.
- Asignación final de la IP (DHCPACK): El servidor confirma la asignación, lo que permite al cliente comenzar a usar la IP.

### Relay DHCP:

Se ha añadido la funcionalidad de Relay DHCP para permitir que los clientes en diferentes subredes se comuniquen con el servidor DHCP central. El Relay Agent actúa como intermediario, recibiendo las solicitudes DHCP de los clientes en una subred y reenviándolas al servidor DHCP, que podría estar en una subred diferente.

El Relay Agent escucha en un puerto dedicado para las solicitudes de los clientes. Cuando recibe un mensaje, agrega su dirección IP en el campo giaddr (gateway IP address) del mensaje DHCP antes de reenviarlo al servidor. De esta manera, el servidor puede identificar la subred de origen del cliente y asignar una IP adecuada. Posteriormente, el relay recibe la respuesta del servidor y la reenvía al cliente.

##  Tipos de Sockets: SOCK_STREAM, SOCK_DGRAM

Los sockets son una interfaz de programación que permite que los procesos se comuniquen entre sí a través de una red. Existen diferentes tipos de sockets que se utilizan para diferentes tipos de comunicación. Los dos tipos más comunes que se pueden usar son:

### 1.	SOCK_STREAM:

Estos son los sockets que se utilizan para crear conexiones basadas en TCP (Transmission Control Protocol), que proporciona una conexión confiable y orientada a la transmisión de datos en secuencia. Los sockets de flujo aseguran que los datos lleguen completos, en orden y sin errores, gracias al control de flujo, la gestión de paquetes y las confirmaciones de recepción.

### 2.	SOCK_DGRAM:

Estos sockets usan el protocolo UDP (User Datagram Protocol), que es más ligero y rápido que TCP, pero no garantiza que los datos lleguen ni que lo hagan en orden. UDP es un protocolo no orientado a la conexión, es decir, los mensajes (o datagramas) se envían sin establecer previamente una conexión establecida y sin confirmación de recepción. Es más adecuado para aplicaciones donde la velocidad es crucial y se puede tolerar cierta pérdida de datos.

## Justificación para el uso de SOCK_DGRAM en DHCP:

El protocolo DHCP está diseñado para funcionar con UDP, lo que implica que, para este proyecto, resulta más conveniente utilizar sockets de tipo SOCK_DGRAM.

### 1.	UDP en DHCP:

- El protocolo DHCP opera sobre UDP debido a que no requiere una conexión establecida entre el cliente y el servidor. Al ser un protocolo que se utiliza para configuraciones iniciales de red, un cliente que recién se conecta a una red puede no tener una dirección IP para establecer una conexión TCP. Por lo tanto, UDP es el protocolo ideal, ya que permite el envío de paquetes sin necesidad de una conexión previa.
- Los mensajes de DHCP, como DHCPDISCOVER, DHCPOFFER, DHCPREQUEST y DHCPACK, se envían como datagramas individuales y no necesitan confirmación de recepción por parte de UDP. Si un mensaje se pierde, el cliente o el servidor simplemente lo retransmite.
- UDP es más eficiente en situaciones donde el cliente necesita obtener rápidamente una dirección IP y otros parámetros de red
- En caso de que un mensaje DHCP no llegue a destino, UDP permite una rápida retransmisión del mensaje, sin la necesidad de romper o restablecer una conexión (como ocurre en TCP). Esto es ideal en redes donde podría haber interferencias o pérdidas esporádicas de paquetes.
- En una red con muchos dispositivos que solicitan direcciones IP al mismo tiempo, UDP permite que el servidor maneje un mayor volumen de solicitudes de manera eficiente, ya que no se necesita el proceso de configuración de conexión que requiere TCP.

**SOCK_STREAM:**

Si se usara un socket de tipo SOCK_STREAM (TCP), sería necesario primero establecer una conexión confiable entre el cliente y el servidor antes de que los datos pudieran transmitirse. Esto tendría las siguientes implicaciones:

- Mayor sobrecarga: TCP garantiza la entrega de paquetes, pero esto introduce una sobrecarga significativa en la comunicación. Cada paquete debe ser confirmado, y si hay pérdida de paquetes, TCP se encarga de retransmitirlos. Este proceso agrega latencia, lo que es innecesario para un protocolo como DHCP, que puede funcionar sin estas garantías.
- Requerimiento de conexión: TCP requiere que los extremos (cliente y servidor) establezcan una conexión antes de intercambiar datos. En DHCP, donde el cliente aún no tiene una IP válida y funcional, este proceso sería mucho más complejo.
- Orientado a conexión: DHCP, por su naturaleza, no necesita conexiones persistentes entre los clientes y el servidor. Una vez que un cliente recibe su dirección IP, la interacción con el servidor finaliza. Esto no se alinea bien con el modelo de TCP, donde las conexiones se mantienen abiertas hasta que se cierran explícitamente.


## Diagrama UML del proyecto

![Diagrama UML Proyecto](https://github.com/Dalolito/DHCP_Protocole/blob/main/Diagrama%20UML%20readme.png)

## ASPECTOS LOGRADOS Y NO LOGRADOS:

### Aspectos logrados:

- Implementación completa del servidor DHCP en C, capaz de asignar direcciones IP dinámicamente a los clientes.
- Manejo correcto de múltiples solicitudes de clientes simultáneos mediante el uso de sockets y concurrencia.
- Soporte para las fases principales del protocolo DHCP: DHCPDISCOVER, DHCPOFFER, DHCPREQUEST y DHCPACK.
- Envío de las opciones de red necesarias, como máscara de subred, puerta de enlace predeterminada, servidor DNS y nombre de dominio.
- Correcta gestión del tiempo de concesión (lease) de las IPs asignadas, incluyendo la renovación y liberación de direcciones IP cuando sea necesario.
- Control de las direcciones IP asignadas y liberadas, registrando las concesiones de forma precisa.

### Aspectos no logrados:

- No se ha logrado implementar la funcionalidad de comunicación entre subredes usando DHCP de manera completa.
- No se ha logrado implementar la aplicación en un servidor en la nube, y el cliente se ejecutó en la misma subred que el servidor.

## CONCLUSIONES:

Este proyecto permitió profundizar en el protocolo DHCP y su implementación mediante la API de sockets. Se desarrolló un servidor DHCP robusto, capaz de manejar múltiples clientes y gestionar concesiones de IP de forma eficiente. La implementación del cliente permitió simular el comportamiento real de un dispositivo que solicita configuraciones de red a un servidor.
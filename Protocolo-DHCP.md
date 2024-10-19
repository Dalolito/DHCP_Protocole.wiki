# Introducción al Protocolo DHCP

## ¿Qué es DHCP?

El Protocolo de Configuración Dinámica de Host (DHCP, por sus siglas en inglés) es un protocolo de red que permite a los dispositivos en una red obtener automáticamente una dirección IP y otros parámetros necesarios para su funcionamiento en la red. DHCP simplifica la configuración de red, eliminando la necesidad de que los usuarios configuren manualmente direcciones IP en cada dispositivo.
DHCP es un protocolo basado en el modelo cliente-servidor, donde un servidor DHCP asigna dinámicamente las direcciones IP y configuraciones de red a los clientes DHCP (dispositivos que solicitan una IP).

## Objetivo de DHCP

El objetivo principal del protocolo DHCP es:
- Asignar dinámicamente direcciones IP a los dispositivos (clientes) cuando se conectan a la red.
- Gestionar eficientemente las direcciones IP para evitar conflictos y duplicaciones.
- Proporcionar configuraciones adicionales de red, como la máscara de subred, puerta de enlace predeterminada, servidores DNS y tiempo de concesión (lease).

## Proceso DHCP

El protocolo DHCP sigue un ciclo de cuatro fases para que el cliente obtenga una dirección IP y otros parámetros de configuración de red. Estas fases son:

### **1. DHCPDISCOVER:**

- El cliente DHCP, al conectarse a la red, envía un mensaje broadcast denominado DHCPDISCOVER para encontrar servidores DHCP disponibles. Este mensaje contiene información como la dirección MAC del cliente y una solicitud de una dirección IP.

### **2. DHCPOFFER:**

- El servidor DHCP recibe la solicitud y responde con un mensaje DHCPOFFER. En este mensaje, el servidor ofrece una dirección IP y otros parámetros de configuración (máscara de subred, puerta de enlace, servidor DNS, etc.). Esta oferta también es enviada como un mensaje broadcast.

### **3. DHCPREQUEST:**

- El cliente recibe la oferta y responde con un mensaje DHCPREQUEST, solicitando formalmente la dirección IP ofrecida. El cliente también puede solicitar la renovación de su concesión de IP con este mensaje si ya ha recibido una dirección IP anteriormente.

### **4. DHCPACK:**

- Finalmente, el servidor DHCP confirma la asignación de la dirección IP enviando un mensaje DHCPACK (Acknowledgment). Este mensaje confirma al cliente que puede comenzar a utilizar la dirección IP asignada y los demás parámetros de red.

### **5. DHCPNAK**

- Si el servidor DHCP no puede asignar la dirección IP (por ejemplo, si ya está en uso), envía un mensaje DHCPNAK (Negative Acknowledgment) rechazando la solicitud. El cliente tendrá que reiniciar el proceso de descubrimiento.

## Parámetros de Configuración de Red

Cuando un cliente recibe una dirección IP a través de DHCP, el servidor también puede proporcionar los siguientes parámetros importantes:

- **Dirección IP:** Identificador único del dispositivo en la red.
- **Máscara de subred:** Indica qué parte de la dirección IP corresponde a la red y cuál a los hosts.
- **Puerta de enlace predeterminada:** Dirección del router o dispositivo que permite la comunicación con otras redes.
- **Servidor DNS:** Dirección del servidor que traduce nombres de dominio en direcciones IP.
- **Tiempo de concesión (lease time)**: Duración durante la cual el cliente puede usar la dirección IP asignada antes de que sea renovada o liberada.

## Diagrama del protocolo DHCP

![Diagrama UML Protocolo DHCP](https://github.com/Dalolito/DHCP_Protocole/blob/main/Diagrama%20documentacion%20UML.png)

## Diagrama de Arquitectura de Red

![Diagrama de arquitectura de red](https://github.com/Dalolito/DHCP_Protocole/blob/main/Diagrama%20de%20redes.png)

Este diagrama ilustra la arquitectura de red empleada en la implementación del protocolo DHCP. La red está compuesta por varios elementos clave:

- Local Network (LAN): Representa la red interna donde los clientes DHCP residen y solicitan direcciones IP. Esta red conecta los dispositivos finales con el servidor DHCP a través de un router.
- Router: Actúa como un puente entre la LAN y el servidor DHCP o el agente relay. Redirige las solicitudes de los clientes hacia el servidor o el relay correspondiente.
- Firewall: Protege la red y regula el tráfico entre la red interna y externa. Filtra las solicitudes DHCP para garantizar la seguridad de las comunicaciones.
- DHCP Relay: Facilita la comunicación entre clientes en subredes diferentes y el servidor DHCP, reenviando las solicitudes desde los clientes hacia el servidor.
- Servidor DHCP: Asigna direcciones IP y otras configuraciones de red a los clientes que lo solicitan mediante DHCPDISCOVER, DHCPOFFER, DHCPREQUEST y DHCPACK.
- External Network (WAN): Representa la conexión externa que podría estar fuera del control de la red local, pero sigue siendo necesaria para la comunicación de red en un entorno más amplio.



## Ventajas del Protocolo DHCP

- Automatización de la configuración de red: DHCP elimina la necesidad de configurar manualmente direcciones IP, lo que reduce errores y ahorra tiempo.
- Gestión eficiente de direcciones IP: Las direcciones IP se asignan de manera dinámica y temporal, lo que permite un uso más eficiente de los recursos de red.
- Escalabilidad: DHCP es esencial en redes grandes o dinámicas donde constantemente se conectan y desconectan dispositivos.
Desafíos y Limitaciones de DHCP
- Dependencia del servidor: Si el servidor DHCP falla, los nuevos dispositivos no podrán obtener una dirección IP, lo que puede interrumpir la conectividad en la red.
- Control limitado sobre las asignaciones: Los administradores de red tienen menos control sobre qué dispositivos obtienen qué direcciones IP, aunque se pueden configurar reservas de direcciones.

## Mensajes Clave en DHCP

**DHCPDISCOVER**

- Primer mensaje enviado por el cliente al servidor para descubrir servidores DHCP.

**DHCPOFFER**

- Respuesta del servidor al cliente con una oferta de dirección IP.

**DHCPREQUEST**

- Solicitud formal del cliente aceptando la oferta de IP realizada por el servidor.

**DHCPACK**

- Confirmación del servidor de que el cliente puede usar la IP asignada.

**DHCPRELEASE**

- Mensaje del cliente liberando la dirección IP cuando ya no la necesita o va a desconectarse.

**DHCPNAK**

- Respuesta negativa del servidor si no puede conceder la IP solicitada.

## Referencias

- https://www.cisco.com/c/en/us/td/docs/routers/ncs4200/configuration/guide/IP/17-1-1/b-dhcp-17-1-1-ncs4200/b-dhcp-17-1-1-ncs4200_chapter_00.pdf
- https://www.youtube.com/watch?v=0T2eA-01w9Y
(work in progress)

# Welcome to the MoRa wiki.

MoRa is a repository including software, hardware configuration and documentation related to the expermenting activities about **LoRa/LoRaWAN** technology carried out in Modena by **Davide Gariselli** and **Alberto Trentadue**.

Repository's resources can be used to implement demos and/or kick-starters for further projects using  **LoRaWAN** as digital communication infrastructure for the **Internet of Things (IoT)**.

Very short introduction to [[LoRa]] and [[LoRaWAN]].

# Reference implementation

MoRa development is aimed to deliver one of the possible implementations of a communication infrastructure for the IoT using [[LoRaWAN]] as network and [[LoRa]] as last hop communication technique. 

## Relatioship with The Things Network

[The Things Network (TTN)](https://www.thethingsnetwork.org/) project is an authoritative example of LoRaWAN infrastructure implemented world-wide in **Open Source** and MoRa holds it as reference for many fundamental aspects.

However, we decided to implement (for now) an infrastructure independently from **TTN** in order be able to study in detail and experiment in first person some LoRaWAN network low-level aspects and issues that are mainly already solved and thus hidden by **TTN**'s software components. 
Nevertheless, We foresee that MoRa should integrate with **TTN** in the next future to actively contribute to **TTN**'s objectives fulfillment which we consider very important and worthy for its motivation, its practices and the effects they have in the IoT development for communities.

## Achitecture
Ours is a minimalist but complete LoRaWAN network implementation and therefore it follows its standard architecture.

![MoRa Architecture](https://github.com/DaveCalaway/MoRa/blob/master/Docs/Images/Arch01.png)

Our implementation includes a **node**, a **gateway** and **Network Server** having both **LoRa Server** and "Application Server" functions. 

![Deployment](https://github.com/DaveCalaway/MoRa/blob/master/Docs/Images/Deploy1.png)

Following pages provide more details on our implementations and testing activities

The [[Minimalistic Node]]
The [[Gateway No.1]]

## The Network Server
As **Network Server** we are currently using a small PC. For testing purposes server hardware is not critical.
The PC is (obviously :wink:) running Linux. Common distros are OK, such as latest versions of Ubuntu, Mint or Debian. 

The Network Server plays the roles of **LoRa Server**, **Application Server** and **IoT Dashboard** all in one.
For the LoRaWAN network controller we have chosen the Open Source [Loraserver.io suite](https://www.loraserver.io/). 

This software set includes an additional component, the **LoRa Gateway Bridge**, as a separate daemon. This component is a middle layer between the LoRa Server and the gateways available geographically and is introduced so that the Loraserver component may communicate using a common **MQTT broker** internally and still exposing a standard **UDP interface** towards the gateways. 

For the Loraserver.io software components installation we followed 100% the installation guides available on the LoraServer.io website:

* [Gateway Bridge](https://www.loraserver.io/lora-gateway-bridge/overview/)
* [LoRa Server](https://www.loraserver.io/loraserver/overview/)
* [Application Server](https://www.loraserver.io/lora-app-server/overview/)

Therefore we will not repeat them here.

The Network Server installation requires the installation of a **MQTT Broker**. The widely used **Mosquitto** broker is suitable for the purpose. It can be installed in the Network Server as a common linux software package:

```
$ apt-get install mosquitto
$ apt-get install mosquitto-clients
```
The Mosquitto MQTT Broker is by default configured to listen on the 1883 TCP port.
This port is then set inside the  the Application Server configuration file `/etc/lora-app-server/lora-app-server.toml`:

```
[application_server]
...
[application_server.integration.mqtt] 
... 
server="tcp://localhost:1883"
```

The Application Server exposes an HTTPS web interface to manage the configuration of the IoT applications integrated in the system. This interface is configured inside the Application Server configuration file `/etc/lora-app-server/lora-app-server.toml`:

```
[application_server]
...
[application_server.external_api]
... 
bind="0.0.0.0:8002"
```
Therefore, the web interface of the Application server will be accessed by a browser at the address:

`https://<network_server_ip>:8002`

Here the server Admin can login to manage the overal configuration.

<p align="center">
<img src="https://github.com/DaveCalaway/MoRa/blob/master/Docs/Images/LoraServer.png" />
</p>

### The LoRa Server data model
Loraserver configuration follows a data model which organizes items needed to implement an end-2-end application over a LoRaWAN network
Below there is a summary of the model entities and they relation, to serve as a guide for the Loraserver configuration:

* **Organizations**: an Organization represents an entity that owns key items of a LoRa infrastructure: Applications, Gateways and Users. It also owns configuration templates for Applications, called Service Profiles, and for Devices, called Device Profiles.
* **Applications**: an Application belongs to one Organization and is associated to one of the possible Service Profiles. 
* **Gateways**: each Gateway belongs to one Organization and is identified by the MAC, which is the string obtained by its interface MAC Address
* **Users**: each User belongs to one Organization and is enabled to access the Application Server data. It may have Admin privileges
* **Devices**: a Device represents a remote node connected to the network via LoRa. It is associated to one of the possible Device Profiles. Each Device belongs to an Application. Each device is uniquely identified by the **DevEUI**. The **DevEUI** must be unique in a Network and in general is assigned by the LoRa Network manager.
When the device registers itself into a LoRa Network (using the **Over-the-Air Activation (OTAA)** mode), it must specify the **AppKey**, a kind of "passkey" to get connected to the right Application. The **AppKey** is configured for each device.

It is important to remember that **DevEUI** and **AppKey** must be **properly configured on the remote note** in order to make the OTAA registration successul.


### Configuring the LoRA Gateways to connect the Network Server
It is necessary to tell the Packet Forwarder on all deployed LoRa gateways which is the Network Server IP address. This IP address must be reachable from the gateways and vice-versa, so usually they are in the same address sub-net.

This is done on the Raspberry gateway host, by configuring the `server_address` settings inside the "gateway_conf" section of the `global_conf.json` file in the `~/LoRa/lora_gateway/bin` directory

```
"gateway_conf": {
                "server_address": "192.168.1.14", 
                "serv_port_up": 1700,
                "serv_port_down": 1700,
                "servers": [ {
                        "server_address": "192.168.1.14",
                        "serv_port_up": 1700,
                        "serv_port_down": 1700,
                        "serv_enabled": true
                } ]
        }
```

As IoT dashboard we are using the Open Source platform [Thingsboard](https://thingsboard.io/). Thingsboard allows for both **local in-premise installation** or as cloud based usage through the **Amazon WS**  infrastructure. 
Of course we have chosen the hardest route :wink:, and we have installed the local package on the Network Server.
Thingsboard has a detailed [installation guide on its website](https://thingsboard.io/docs/user-guide/install/linux/), therefore it is recommended to follow that.

## #1 Demo implementation

As first demo for end-2-end test purpose we have implemented a IoT classic about simple applications, that is a **LoRaWAN connected temperature & humidity sensor**. 

In this application a DHT22 temperature & humidity sensor is read by an Arduino Mini board and its values are send over the LoRa link to an Application Server passing through the LoRa Gateway, the Gateway Bridge and the LoRa Server. These reading are then re-routed to Thingsboard and displayed into graphs in a dashboard.

The sensor node implementation is described [above](https://github.com/DaveCalaway/MoRa/wiki#the-node).

### The data packet over LoRA
LoRa communication is fully oriented to the minimal usage of energy by the remote sensors. Besides the inherent low power required to establish the radio link with the gateway, every possible care must be taken to reduce  power consumption at the remote node. Data transmission is one of the most power consuming operation performed by the remote node, therefore it is important to reduce transmit time to the very minimum possible.

In our [Arduino code](https://github.com/DaveCalaway/MoRa/tree/master/Devices/Arduino/LoraWAN/otaa-DHT22), we have reduced the amount of transmitted data **to only 3 bytes**:
* One byte for the temperature
* One byte for the relative humidity
* A terminating '\0' character

These bytes are copied into a 3-character string and this string is then passed to the LMIC routine to be sent at the appropriate time slot over the LoRa link.

### Gateway relay to the Network Server
The 3-character string is received as LoRa packet by the gateway and then encapsulated into a JSON document to be relayed to the Network Server (via the Gateway Bridge).
The JSON document includes a number of other fields including, among others, the gateway identifier, location and operational status and the link signal strength perceived from the node.

The Gateway Bridge on the Network Server encapsulates in turn the JSON document into an MQTT message directed to the LoRa server. The MQTT topic used to relay the JSON document to the LoRa Server has the form `gateway/<gateway_mac>/rx`

The LoRa Server receives the document and based on the application and device identifiers (AppEUI and DevEUI), forwards the message to the appropriate Application Server (consider that there may be more than one Application Servers in a deployment)

An important operation is to extract the application data from the JSON document and translate it into usable format (remember that the application data is stil a 3-character string included in the JSON). For this reason the LoRa Server configuration includes the possibility to configure a **Decoder** for each application deployed.
The **Decoder** is a piece of JavaScript code that takes the JSON document as input and replace the raw data string sent by the remote node in meaningful fields within the JSNO document.
In our example the Decoder defined for our demo is:

```
// Decode decodes an array of bytes into an object.
//  - fPort contains the LoRaWAN fPort number
//  - bytes is an array of bytes, e.g. [225, 230, 255, 0]
// The function must return an object, e.g. {"temperature": 22.5}
function Decode(fPort, bytes) {
  var myObject = {};
  var humid = Number(bytes[0]).toString();
  var tmp = Number(bytes[1]).toString();
  myObject.temp = tmp;
  myObject.hum = humid;
  return myObject;
}
```
This piece of code has the effect to modify the JSON so that two additional fields **"temp"** and **"hum"** are added in the JSON data object, derived by reading the 2 bytes transmitted by the remote node.

## Tests
Initial tests have been carried out at the [MakeIt Modena](https://www.comune.modena.it/makeitmodena) maker space. Indoor radio coverage test have been performed with positive results by moving the node around in the same floor and also down to the lower floor of the MakeIt building.

Here are a couple of pictures of the testing activities with successful end-2-end integration 

(more pictures will follow...)

<p align="center">
<img src="https://github.com/DaveCalaway/MoRa/blob/master/Docs/Images/test01.jpg" width="640">
<img src="https://github.com/DaveCalaway/MoRa/blob/master/Docs/Images/test02.jpg" width="640">
</p>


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

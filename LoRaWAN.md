**LoRaWAN** stands for **LoRa Wide Area Network**, a digital network covering geographic areas and using [[LoRa]] modulation to connect **nodes** (devices) with **applications**. 

## General architecture of a LoRaWAN network

The following are the fundamental items making up a LoRaWAN network infrastructure:
* **Nodes**: Devices of diverse nature implementing the physical parts of a IoT network: sensors, actuators, display e many others, all having a radio link using [[LoRa]] modulation.
* **Gateway**: Items bridging between the LoRa devices communication and the Internet. A LoRaWAN network may have many gateways to cover several geographical areas which are not connectable with a single LoRa radio link. Communication between gateways and device has a "star topology", meaning that each node communicates with one and only one gateway at time and there is no routing among nodes. 
The gateway includes a software component called the **"Packet forwarder"** translating each data packet from a LoRa link into a [TCP/IP](https://en.wikipedia.org/wiki/Internet_protocol_suite) data packet routed on the Internet and vice-versa.
* **Network Server**: A software system managing the fundamental services needed to integrate devices and applications with the network infrastructure. They handle, for example, the gateways' status tracking, 
communication secuirty, data routing to and from applications, etc. The Network Server communicates with gateways through the Internet.
* **Application Server**: One or more software systems enabling IoT applications implementation by means of the LoRaWAN infrastructure. These systems host the software components specific for the individual applications or components translating and/or forwarding data communication towards servers external to the infrastructure. They handle the end-2-end application logic between all the actors of a networked application, from nodes to users. 
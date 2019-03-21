For the implementation of the first minimalistic LoRa remote node we have employed the following components:

* **Arduino Mini** accessed by means of an FTDI serial interface
* **HopeRF RF96** LoRa TX/RX module (see [HopeRF website about LoRa transceiver](http://www.hoperf.com/rf_transceiver/lora/)

The node schematic is available in this repository under [Devices/Arduino/LoraWAN/Arduino%20_connections](https://github.com/DaveCalaway/MoRa/tree/master/Devices/Arduino/LoraWAN/Arduino%20_connections)

<p align="center">
<img src="https://github.com/DaveCalaway/MoRa/blob/master/Devices/Arduino/LoraWAN/Arduino%20_connections/Arduino_connection_bb.jpg" width="640">
</p>

Here is the breadboard level implementation of the node:
<p align="center">
<img src="https://github.com/DaveCalaway/MoRa/blob/master/Docs/Images/Node1.jpg" width="640">
</p>

The Arduino Software is derived from the open source project [LMIC](https://github.com/matthijskooijman/arduino-lmic) available on Github. **LMIC** has been developed to integrate Arduino to **The Things Network** infastructure, but can be used for any LoRa network with very few changes.

The Arduino code we used is available in this repository under the [Devices/Arduino/LoraWAN/otaa-DHT22](https://github.com/DaveCalaway/MoRa/tree/master/Devices/Arduino/LoraWAN/otaa-DHT22) folder and is a direct porting of the LMIC code (there are still references to **TTN** in the comments).
In particulra it is necessary to configure two important identifier to ensure proper registration into the LoRa network: the **DevEUI** and the **AppKey**. See [below](https://github.com/DaveCalaway/MoRa/wiki/Home/_edit#the-lora-server-data-model) for explanation about these two items.


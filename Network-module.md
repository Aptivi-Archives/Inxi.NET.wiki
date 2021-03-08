## Network module

This lists information about the network cards that are parsed by Inxi. You can use the below properties to learn more about its information.

You can call the module either by enumerating through the entire dictionary of the network cards, or you can use the card name directly as follows:
```vb
HardwareInfo.Network("Realtek PCIe GBE Family Controller").<property>
```
which `<property>` is:

| Property       | Type   | Description
|:---------------|:-------|:------------
| .Name          | String | Network card name
| .Driver        | String | Driver used
| .DriverVersion | String | Driver version used<sup>1</sup>
| .Duplex        | String | Network duplex<sup>1</sup>
| .Speed         | String | Network speed
| .State         | String | Network state
| .MacAddress    | String | MAC Address
| .DeviceID      | String | Device ID

<sup>1</sup>Not implemented in Windows
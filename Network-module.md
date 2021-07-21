## Network module

This lists information about the network cards that are parsed by Inxi. You can use the below properties to learn more about its information.

Module name according to each operating system:

| OS      | Module name
|:--------|-------------
| Linux   | 006#Network
| Windows | Win32_NetworkAdapter
| macOS   | SPNetworkDataType

You can call the module either by enumerating through the entire dictionary of the network cards, or you can use the card name directly as follows:
```vb
HardwareInfo.Network("Realtek PCIe GBE Family Controller").<property>
```
which `<property>` is:

| Property       | Type   | Description
|:---------------|:-------|:------------
| .Name          | String | Network card name<sup>2</sup>
| .Driver        | String | Driver used<sup>2</sup>
| .DriverVersion | String | Driver version used<sup>2</sup>
| .Duplex        | String | Network duplex<sup>1</sup>
| .Speed         | String | Network speed
| .State         | String | Network state<sup>2</sup>
| .MacAddress    | String | MAC Address
| .DeviceID      | String | Device ID
| .BusID         | String | Device ID<sup>1</sup><sup>2</sup>
| .ChipID        | String | Device ID<sup>2</sup>

<sup>1</sup>Not implemented in Windows

<sup>2</sup>Not implemented in macOS
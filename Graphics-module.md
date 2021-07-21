## Graphics module

This lists information about the graphics cards that are parsed by Inxi. You can use the below properties to learn more about its information.

NOTE: Not implemented in macOS.

Module name according to each operating system:

| OS      | Module name
|:--------|-------------
| Linux   | 004#Graphics
| Windows | Win32_VideoController
| macOS   | SPDisplaysDataType

You can call the module either by enumerating through the entire dictionary of the graphics cards, or you can use the graphics card name directly as follows:
```vb
HardwareInfo.GPU("NVIDIA GeForce RTX 3080 SUPER").<property>
```
which `<property>` is:

| Property       | Type   | Description
|:---------------|:-------|:------------
| .Name          | String | Graphics card name
| .Driver        | String | Driver used
| .DriverVersion | String | Driver version used
| .BusID         | String | Device ID<sup>1</sup><sup>2</sup>
| .ChipID        | String | Device ID

<sup>1</sup>Not implemented in Windows

<sup>2</sup>Not implemented in macOS
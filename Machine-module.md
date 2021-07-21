## Machine module

This lists information about the machine that is parsed by Inxi. You can use the below properties to learn more about its information.

Module name according to each operating system:

| OS      | Module name
|:--------|-------------
| Linux   | 001#Machine
| Windows | Win32_ComputerSystem<br>Win32_BaseBoard
| macOS   | SPHardwareDataType

You can call the module as follows:
```vb
HardwareInfo.Machine.<property>
```
which `<property>` is:

| Property          | Type    | Description
|:------------------|:--------|:------------
| .Type             | String  | Machine type (Desktop or Laptop)
| .Product          | String  | Machine product name
| .System           | String  | Machine system name
| .Chassis          | String  | Machine chassis<sup>1</sup>
| .MoboManufacturer | String  | Motherboard manufacturer
| .MoboModel        | String  | Motherboard model

<sup>1</sup>Not implemented in Windows
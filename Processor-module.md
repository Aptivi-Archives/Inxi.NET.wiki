## Processor module

This lists information about the processors that are parsed by Inxi. You can use the below properties to learn more about its information.

Module name according to each operating system:

| OS      | Module name
|:--------|-------------
| Linux   | 003#CPU
| Windows | Win32_Processor
| macOS   | SPHardwareDataType

You can call the module either by enumerating through the entire dictionary of the processors, or you can use their names directly as follows:
```vb
HardwareInfo.CPU("Intel(R) Core(TM) i7-8700 @ 3.20GHz").<property>
```
which `<property>` is:

| Property       | Type    | Description
|:---------------|:--------|:------------
| .Name          | String  | CPU name<sup>3</sup>
| .Topology      | String  | CPU topology<sup>1</sup> <sup>3</sup>
| .Type          | String  | CPU type<sup>3</sup>
| .Bits          | Integer | CPU bits (32-bit or 64-bit)<sup>3</sup>
| .Milestone     | String  | CPU milestone<sup>1</sup> <sup>3</sup>
| .Flags         | String  | CPU flags<sup>3</sup>
| .L2            | String  | L2 cache size
| .L3            | Integer | L3 cache size<sup>2</sup>
| .Rev           | String  | CPU rev<sup>1</sup> <sup>3</sup>
| .BogoMips      | Integer | CPU bogomips<sup>1</sup> <sup>3</sup>
| .Speed         | String  | CPU speed

<sup>1</sup>Not implemented in Windows.

<sup>2</sup>Not implemented in Linux.

<sup>3</sup>Not implemented in macOS.
## Processor module

This lists information about the processors that are parsed by Inxi. You can use the below properties to learn more about its information.

You can call the module either by enumerating through the entire dictionary of the processors, or you can use their names directly as follows:
```vb
HardwareInfo.CPU("Intel(R) Core(TM) i7-8700 @ 3.20GHz").<property>
```
which `<property>` is:

| Property       | Type    | Description
|:---------------|:--------|:------------
| .Name          | String  | CPU name
| .Topology      | String  | CPU topology<sup>1</sup>
| .Type          | String  | CPU type
| .Bits          | Integer | CPU bits (32-bit or 64-bit)
| .Milestone     | String  | CPU milestone<sup>1</sup>
| .Flags         | String  | CPU flags
| .L2            | String  | L2 cache size
| .Speed         | String  | CPU speed

<sup>1</sup>Not implemented in Windows.
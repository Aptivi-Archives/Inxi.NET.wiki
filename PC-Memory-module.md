## PC Memory module

This lists information about the PC memory that is parsed by Inxi. You can use the below properties to learn more about its information.

Module name according to each operating system:

| OS      | Module name
|:--------|-------------
| Linux   | 011#Info > 002#Memory
| Windows | Win32_OperatingSystem
| macOS   | SPHardwareDataType

You can call the module as follows:
```vb
HardwareInfo.RAM.<property>
```
which `<property>` is:

| Property       | Type   | Description
|:---------------|:-------|:------------
| .TotalMemory   | String | Total memory<sup>1</sup>
| .UsedMemory    | String | Used memory<sup>1</sup> <sup>3</sup>
| .FreeMemory    | String | Free memory<sup>1</sup> <sup>2</sup> <sup>3</sup>

<sup>1</sup>Memory is automatically GiB in Inxi on Unix systems, and is in bytes on Windows systems.

<sup>2</sup>Not implemented in Inxi

<sup>3</sup>Not implemented in macOS
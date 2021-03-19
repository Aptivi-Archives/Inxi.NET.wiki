## System module

This lists information about the system that is parsed by Inxi. You can use the below properties to learn more about its information.

Module name according to each operating system:

| OS      | Module name
|:--------|-------------
| Linux   | 000#System
| Windows | Win32_OperatingSystem
| macOS   | SPSoftwareDataType

You can call the module as follows:
```vb
HardwareInfo.System.<property>
```
which `<property>` is:

| Property        | Type    | Description
|:----------------|:--------|:------------
| .Hostname       | String  | Host name<sup>2</sup>
| .SystemVersion  | String  | Linux kernel version or Windows NT kernel version
| .SystemBits     | Integer | System bits<sup>2</sup>
| .SystemDistro   | String  | System name
| .DesktopManager | String  | Desktop manager<sup>1</sup> <sup>2</sup>
| .WindowManager  | String  | Window manager<sup>1</sup> <sup>2</sup>
| .DisplayManager | String  | Display manager<sup>1</sup> <sup>2</sup>

<sup>1</sup>Not implemented in Windows

<sup>2</sup>Not implemented in macOS
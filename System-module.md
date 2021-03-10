## System module

This lists information about the system that is parsed by Inxi. You can use the below properties to learn more about its information.

You can call the module as follows:
```vb
HardwareInfo.System.<property>
```
which `<property>` is:

| Property        | Type    | Description
|:----------------|:--------|:------------
| .Hostname       | String  | Host name
| .SystemVersion  | String  | Linux kernel version or Windows NT kernel version
| .SystemBits     | Integer | System bits
| .SystemDistro   | String  | System name
| .DesktopManager | String  | Desktop manager<sup>1</sup>
| .WindowManager  | String  | Window manager<sup>1</sup>
| .DisplayManager | String  | Display manager<sup>1</sup>

<sup>1</sup>Not implemented in Windows
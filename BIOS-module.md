## BIOS module

This lists information about BIOS that is parsed by Inxi. You can use the below properties to learn more about its information.

NOTE: Not implemented in macOS.

Module name according to each operating system:

| OS      | Module name
|:--------|-------------
| Linux   | 001#Machine
| Windows | Win32_BIOS
| macOS   | Unknown

You can call the module as follows:
```vb
HardwareInfo.BIOS.<property>
```
which `<property>` is:

| Property  | Type    | Description
|:----------|:--------|:------------
| .BIOS     | String  | BIOS name
| .Date     | String  | BIOS release date
| .Version  | String  | BIOS version
## Sound module

This lists information about the sound cards that are parsed by Inxi. You can use the below properties to learn more about its information.

NOTE: Not implemented in macOS.

Module name according to each operating system:

| OS      | Module name
|:--------|-------------
| Linux   | 005#Audio
| Windows | Win32_SoundDevice
| macOS   | SPAudioDataType

You can call the module either by enumerating through the entire dictionary of the sound cards, or you can use their names directly as follows:
```vb
HardwareInfo.Sound("Creative X-Fi Audio Processor (WDM)").<property>
```
which `<property>` is:

| Property | Type    | Description
|:---------|:--------|:------------
| .Name    | String  | Sound card name
| .Vendor  | String  | Sound card vendor
| .Driver  | String  | Sound card driver
| .BusID   | String  | Device ID<sup>1</sup><sup>2</sup>
| .ChipID  | String  | Device ID<sup>2</sup>

<sup>1</sup>Not implemented in Windows

<sup>2</sup>Not implemented in macOS
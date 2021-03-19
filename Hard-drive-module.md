## Hard drive module

This lists information about the hard drives that are parsed by Inxi. You can use the below properties to learn more about its information.

Module name according to each operating system:

| OS      | Module name
|:--------|-------------
| Linux   | 007#Drives
| Windows | Win32_DiskDrive<br>Win32_DiskPartition<br>Win32_LogicalDisk
| macOS   | SPStorageDataType

You can call the module either by enumerating through the entire dictionary of the hard drives, or you can use their names directly as follows:
```vb
HardwareInfo.HDD("TOSHIBA DT01ACA100").<property>
```
which `<property>` is:

| Property       | Type                             | Description
|:---------------|:---------------------------------|:------------
| .ID            | String                           | Drive ID
| .Size          | String                           | Drive size<sup>1</sup>
| .Model         | String                           | Drive model
| .Vendor        | String                           | Drive vendor<sup>3</sup>
| .Speed         | String                           | Drive speed<sup>2</sup> <sup>3</sup>
| .Serial        | String                           | Drive serial number
| .Partitions    | Dictionary(Of String, Partition) | [[Drive partitions]]<sup>3</sup>

<sup>1</sup>Drive size is automatically GiB in Inxi on Unix systems, and is in bytes on Windows systems.

<sup>2</sup>Not implemented in Windows.

<sup>3</sup>Not implemented in macOS.
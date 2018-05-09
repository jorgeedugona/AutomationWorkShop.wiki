## 1. Connecting to the ONTAP Cluster
`Connect-NcController 10.67.12.59`
<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/POSH/POSH-Connect-NcController.PNG?raw=true" alt="Main Menu"/>
</p>


## 2. show cluster information
`Get-NcCluster`

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/POSH/POSH-Get-NcCluster.PNG?raw=true" alt="Main Menu"/>
</p>

## 3. show node information
`Get-NcNode`
 
<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/POSH/POSH-Get-NcNode.PNG?raw=true" alt="Main Menu"/>
</p>

## 4. show the number of disks assigned to each controller
`Get-NcDisk | %{ $_.DiskOwnershipInfo.HomeNodeName } | Group-Object`
 
<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/POSH/POSH-Get-NcDisk0.PNG?raw=true" alt="Main Menu"/>
</p>

## 5. show a summary of disk status
`Get-NcDisk | %{ $_.DiskRaidInfo.ContainerType } | Group-Object`
 
<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/POSH/POSH-Get-NcDisk1.PNG?raw=true" alt="Main Menu"/>
</p>

## 6. show failed disks
`Get-NcDisk | ?{ $_.DiskRaidInfo.ContainerType -eq "broken" }`
 
<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/POSH/POSH-Get-NcDisk2.PNG?raw=true" alt="Main Menu"/>
</p>

## 7. show root aggregates
`Get-NcAggr | ?{ $_.AggrRaidAttributes.HasLocalRoot -eq $true }`

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/POSH/POSH-Get-NcAggr0.PNG?raw=true" alt="Main Menu"/>
</p>

## 8. show Data aggregates
`Get-NcAggr | ?{ $_.AggrRaidAttributes.HasLocalRoot -eq $false }`

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/POSH/POSH-Get-NcAggr1.PNG?raw=true" alt="Main Menu"/>
</p>

## 9 create a new SVM
## 9.1 Replace the "x" to create the $svmName variable (e.g. Automation3)
`$svmName = "AutomationX"`

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/POSH/POSH-%24svmName.PNG?raw=true" alt="Main Menu"/>
</p>

## 9.2 Create $rootAggrName variable to keep the data aggregates
`$rootAggrName = Get-NcAggr | ?{ $_.AggrRaidAttributes.HasLocalRoot -eq $false }`

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/POSH/POSH-%24rootAggrName.PNG?raw=true" alt="Main Menu"/>
</p>

## 9.3 Creating a hashtable to create SVM 
```
$SVMAutomation = @{
    # Name for the SVM
    "Name" = $svmName;

    # The name of the root volume, easy to keep track of
    # by using the SVM name in the name of the root vol
    "RootVolume" = "$($svmName)_root";

    # The aggregate to create the root volume on
    "RootVolumeAggregate" = $rootAggrName[0];

    # The NSS setting, use "file" if unsure
    "NameServerSwitch" = "file";

    # will vary based on how you're accessing the volumes
    # unix = NFS, iSCSI, and/or FC/FCoE
    # ntfs = CIFS/SMB
    # mixed = all of the above
    "RootVolumeSecurityStyle" = "unix";

    # language, C.UTF-8 is a good default if unsure
    "Language" = "C.UTF-8";
}
```

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/POSH/POSH-%24SVMAutomation.PNG?raw=true" alt="Main Menu"/>
</p>

## 9.4 Creating SVM
`New-NcVserver @SVMAutomation`

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/POSH/POSH-New-NcVserver.PNG?raw=true" alt="Main Menu"/>
</p>

## 12. Create network interface
## 12.1 Create a variable with the IP address
`$Address = "10.67.12.x"`

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/POSH/POSH-%24Address.PNG?raw=true" alt="Main Menu"/>
</p>


## 12.2 Create a variable with the NetMask
`$NetMask = "255.255.255.0"`

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/POSH/POSH-%24Netmask.PNG?raw=true" alt="Main Menu"/>
</p>

## 12.3 Create a variable with the node information
`$Node = Get-NcNode`

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/POSH/POSH-%24Node.PNG?raw=true" alt="Main Menu"/>
</p>

## 12.4 Create a hashtable to create LIF 

```
$LIF_Interface = @{

    #Name of the LIF
    "Name" = $svmName+'_lif_node1';

    #Name of the SVM
    "Vserver" = $svmName;

    #Role of the LIF ()
    "Role" = "Data";
         
    #Node 1
    "Node" = $Node[0].Node

    #Port in node 1
    "Port" = "a0a-20";

    #Data Protocols (e.g. nfs, cifs, iscsi, fcp)
    "DataProtocols" = "nfs";

    #IP Address
    "Address" = $Address;

    #Netmask
    "Netmask" = $NetMask;

    #Specifies the administrative status of the LIF.
    "AdministrativeStatus" = "up";
}
```

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/POSH/POSH-%24LIF_Interface.PNG?raw=true" alt="Main Menu"/>
</p>

## 12.5 Creating NetInterface
`New-NcNetInterface @LIF_Interface`

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/POSH/POSH-New-NcNetInterface.PNG?raw=true" alt="Main Menu"/>
</p>

## 12.6 Create a default gateway
`New-NcNetRoute -Destination 0.0.0.0/0 -Gateway 10.67.12.1 -Metric 20 -VserverContext $svmName`

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/POSH/POSH-New-NcNetRoute.PNG?raw=true" alt="Main Menu"/>
</p>

## 12.7 Test connectivity with the Ping command.
`ping 10.67.12.x`

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/POSH/POSH-Ping.PNG?raw=true" alt="Main Menu"/>
</p>

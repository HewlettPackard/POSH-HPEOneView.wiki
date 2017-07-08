<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## New-HPOVNetwork
<p>
Creates one or more new Ethernet or Fibre-Channel networks on the appliance.

### SYNTAX
<p>
<pre><code>New-HPOVNetwork [-Name] &lt;String&gt; [-Type] &lt;String&gt; [-VlanId] &lt;Int32&gt; [-Subnet] &lt;Object&gt; [-VLANType] &lt;String&gt; [-Purpose] &lt;String&gt; [-SmartLink] &lt;Boolean&gt; [-PrivateNetwork] &lt;Boolean&gt; [-TypicalBandwidth] &lt;Int32&gt; [-MaximumBandwidth] &lt;Int32&gt;[ [-Async] &lt;SwitchParameter&gt;][ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVNetwork [-Name] &lt;String&gt; [-VlanRange] &lt;String&gt; [-Type] &lt;String&gt; [-VLANType] &lt;String&gt; [-Purpose] &lt;String&gt; [-SmartLink] &lt;Boolean&gt; [-PrivateNetwork] &lt;Boolean&gt; [-TypicalBandwidth] &lt;Int32&gt; [-MaximumBandwidth] &lt;Int32&gt;[ [-Async] &lt;SwitchParameter&gt;][ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVNetwork [-Name] &lt;String&gt; [-Type] &lt;String&gt; [-VlanId] &lt;Int32&gt; [-TypicalBandwidth] &lt;Int32&gt; [-MaximumBandwidth] &lt;Int32&gt; [-ManagedSan] &lt;Object&gt;[ [-Async] &lt;SwitchParameter&gt;][ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVNetwork [-Name] &lt;String&gt; [-Type] &lt;String&gt; [-TypicalBandwidth] &lt;Int32&gt; [-MaximumBandwidth] &lt;Int32&gt; [-LinkStabilityTime] &lt;Int32&gt; [-AutoLoginRedistribution] &lt;Boolean&gt; [-FabricType] &lt;String&gt; [-ManagedSan] &lt;Object&gt;[ [-Async] &lt;SwitchParameter&gt;][ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVNetwork [-ImportFile] &lt;String&gt;[ [-Async] &lt;SwitchParameter&gt;][ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Create a new network resource, including its default connection type.  Network definitions can be supplied as direct CmdLet parameters or as input from a file containing the network definition in JSON format.

To create an Ethernet Network for Image Streamer, use the following paramters:

	* Name
	* VlanType = Untagged
	* IPv4Subnet Object
	* Purpose = Management


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Async &lt;SwitchParameter&gt;<p>
Use this parameter to immediately return the async task.  By default, the Cmdlet will wait for the task to complete.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -AutoLoginRedistribution &lt;Boolean&gt;<p>
Used for login balancing when logins are not distributed evenly over the Fibre Channel links (for example, when an uplink that was down becomes available).

True: Login redistribution is initiated automatically when the link stability time expires.
False: Login redistribution must be initiated manually.

This parameter is not applicable for Direct Attach Fabric Types.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -FabricType &lt;String&gt;<p>
Valid values are DirectAttach and FabricAttach. Defaults to FabricAttach

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>FabricAttach</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ImportFile &lt;String&gt;<p>
Full path and file name of a JSON formatted input file containing network definitions.

<table><tbody><tr><td>Aliases</td><td>i, import</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -LinkStabilityTime &lt;Int32&gt;<p>
The time in seconds the appliance waits before reconnecting to a link that was previously offline (Login redistribution). This interval prevents connection loss due to reconnecting to a link that is unstable (going online and offline repeatedly).

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>30</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ManagedSan &lt;Object&gt;<p>
Managed SAN Object or Name.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -MaximumBandwidth &lt;Int32&gt;<p>
Maximum amount of bandwidth to assign, specified in Mbps.  Default value is 10000.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>20000</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
Required object to provide a display name for the network being created.
If specifying the -VlanRange parameter, this will become the Nework Name Prefix (i.e. 'VLAN' will become 'VLAN-[vlanid]'.)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -PrivateNetwork &lt;Boolean&gt;<p>
Default value is FALSE.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Purpose &lt;String&gt;<p>
A description of the network's role within the logical interconnect.  Accepted values in string format are:

	* General
	* Management
	* VMMigration
	* FaultTolerance
	* iSCSI

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>General</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -SmartLink &lt;Boolean&gt;<p>
Default value is TRUE.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>True</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Subnet &lt;Object&gt;<p>
An IPv4 Subnet Object that will be associated with a specific Ethernet Network and VLAN.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Type &lt;String&gt;<p>
Required value that specifies the type of Network Resource to create.  Allowed values are:

	* Ethernet
	* FC
	* FibreChannel
	* FCoE

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>Ethernet</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -TypicalBandwidth &lt;Int32&gt;<p>
Preferred amount of bandwidth to assign, specified in Mbps.  Default value is 2500.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>2500</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VLANType &lt;String&gt;<p>
The type of VLAN configuration for the Ethernet Network.  This setting is only applicable for the Uplink Set configuration, and not the Network Set it could be assigned to.  Accepted values are 
            
	* Tagged
	* Tunnel
	* Access

Default value is Tagged.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>Tagged</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VlanId &lt;Int32&gt;<p>
The Virtual LAN (VLAN) identification number assigned to the network. The VLAN ID must be unique. The VLAN ID cannot be changed once the network has been created.

When creating an Ethernet Network on an HPE Synergy Composer, Vlan ID 1 is not a valid ID.  The allowed range is 2-4095.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VlanRange &lt;String&gt;<p>
VLAN Range of networks to create.  Can be consecutive, non-consecutive or a combination of both.

e.g. -VLANRange "10-90,94,96,200-210"

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**HPOneView.Storage.ManagedSan [System.Management.Automation.PSCustomObject]**_
 ManagedSan resource object to be assigned to a FC or FCoE Network


### Return Values

_**System.Collections.ArrayList**_
 
A custom status object or array of objects containing the following PsCustomObject keys:
 
 * Name - name of the network object attempted to be created * Status - status of the creation attempt (Failed for http error return; Complete if a task object is returned)
 * Description - Task object or Error object * Exception -  System.Management.Automation.ErrorRecord object of the error generated


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> New-HPOVNetwork -type Ethernet -name MyNetwork1 -vlanid 100 -typicalbandwidth 5000 -maximumbandwidth 7500
</pre>
Creates new Ethernet Network type, with "MyNetwork1" name, VLAN ID 100, and specifies preferred bandwidth to 5Gb/s and max to 7.5Gb/s.  Network will be created on all connected appliances.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> New-HPOVNetwork -type Ethernet -name MyNetwork1 -vlanid 100 -typicalbandwidth 5000 -maximumbandwidth 7500 -Appliance MyAppliance
</pre>
Creates new Ethernet Network type, with "MyNetwork1" name, VLAN ID 100, an dspecifies preferred bandwidth to 5Gb/s and max to 7.5Gb/s to be created on 'MyAppliance'


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> $Connection1 = Connect-HPOVMgmt MyAppliance1.domain.local Administrator MyPassword
PS C:\> $Connection2 = Connect-HPOVMgmt MyAppliance2.domain.local Administrator MyPassword
PS C:\> New-HPOVNetwork -type Ethernet -name MyNetwork1 -vlanid 100 -typicalbandwidth 5000 -maximumbandwidth 7500 -Appliance $Connection1,$Connection2

</pre>
Creates new Ethernet Network type, with 'MyNetwork1' name, VLAN ID 100, an dspecifies preferred bandwidth to 5Gb/s and max to 7.5Gb/s to be created on 'MyAppliance1' and 'MyAppliance2' using the connection objects.


 <pre> -------------------------- EXAMPLE 4 --------------------------<p>
PS C:\> 10,20,30,40,50,60 | % { New-HPOVNetwork -type Ethernet -name "VLAN $_" -vlanid $_ }
</pre>
Create multiple Ethernet Networks.


 <pre> -------------------------- EXAMPLE 5 --------------------------<p>
PS C:\> 10,20,30,40,50,60 | % { New-HPOVNetwork -type Ethernet -name "VLAN $_-A" -vlanid $_ }
PS C:\> 10,20,30,40,50,60 | % { New-HPOVNetwork -type Ethernet -name "VLAN $_-B" -vlanid $_ }

</pre>
Create Ethernet Networks for an Active/Active configuration.


 <pre> -------------------------- EXAMPLE 6 --------------------------<p>
PS C:\> New-HPOVNetwork -name "VLAN A Side" -vlanRange "10,20,30,40,50,60"
PS C:\> New-HPOVNetwork -name "VLAN B Side" -VlanRange "10,20,30,40,50,60"

</pre>
Create Ethernet Networks for an Active/Active configuration using the -VlanRange parameter.


 <pre> -------------------------- EXAMPLE 7 --------------------------<p>
PS C:\> New-HPOVNetwork -type FC -name "Fabric A" -typicalBandwidth 2000 -maximumBandwidth 4000
</pre>
Creates a new FC network type, called 'Fabric A' and preferred bandwidth is 2Gb/s and max is 4Gb/s.


 <pre> -------------------------- EXAMPLE 8 --------------------------<p>
PS C:\> New-HPOVNetwork -type FC -name "Fabric A" -typicalBandwidth 2000 -maximumBandwidth 4000 -fabricType FabricAttach -managedSAN Fabric_A
</pre>
Creates a new FC network type, called 'Fabric A', preferred bandwidth is 2Gb/s and max is 4Gb/s, and is associated with a Managed SAN Fabric.


 <pre> -------------------------- EXAMPLE 9 --------------------------<p>
PS C:\> New-HPOVNetwork -importFile "c:\OneViewInput\myNewNets.json"
</pre>
Creates the network(s) defined in the input file myNewNets.json



### Related Links

* [Get-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)
* [Set-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVNetwork)
* [Remove-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVNetwork)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## New-HPOVNetwork
<p>
Creates one or more new Ethernet or Fibre-Channel networks on the appliance.

### SYNTAX
<p>
<pre><code>New-HPOVNetwork [-Name] &lt;String&gt; [-Type] &lt;String&gt; [-VlanId] &lt;Int32&gt; [-Subnet] &lt;Object&gt; [-VLANType] &lt;String&gt; [-Purpose] &lt;String&gt; [-SmartLink] &lt;Boolean&gt; [-PrivateNetwork] &lt;Boolean&gt; [-TypicalBandwidth] &lt;Int32&gt; [-MaximumBandwidth] &lt;Int32&gt;[ [-Async] &lt;SwitchParameter&gt;][ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVNetwork [-Name] &lt;String&gt; [-VlanRange] &lt;String&gt; [-Type] &lt;String&gt; [-VLANType] &lt;String&gt; [-Purpose] &lt;String&gt; [-SmartLink] &lt;Boolean&gt; [-PrivateNetwork] &lt;Boolean&gt; [-TypicalBandwidth] &lt;Int32&gt; [-MaximumBandwidth] &lt;Int32&gt;[ [-Async] &lt;SwitchParameter&gt;][ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVNetwork [-Name] &lt;String&gt; [-Type] &lt;String&gt; [-VlanId] &lt;Int32&gt; [-TypicalBandwidth] &lt;Int32&gt; [-MaximumBandwidth] &lt;Int32&gt; [-ManagedSan] &lt;Object&gt;[ [-Async] &lt;SwitchParameter&gt;][ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVNetwork [-Name] &lt;String&gt; [-Type] &lt;String&gt; [-TypicalBandwidth] &lt;Int32&gt; [-MaximumBandwidth] &lt;Int32&gt; [-LinkStabilityTime] &lt;Int32&gt; [-AutoLoginRedistribution] &lt;Boolean&gt; [-FabricType] &lt;String&gt; [-ManagedSan] &lt;Object&gt;[ [-Async] &lt;SwitchParameter&gt;][ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVNetwork [-ImportFile] &lt;String&gt;[ [-Async] &lt;SwitchParameter&gt;][ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Create a new network resource, including its default connection type.  Network definitions can be supplied as direct CmdLet parameters or as input from a file containing the network definition in JSON format.

To create an Ethernet Network for Image Streamer, use the following parameters:

* Name
* VlanType = Untagged
* IPv4Subnet Object
* Purpose = Management


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Async &lt;SwitchParameter&gt;<p>
Use this parameter to immediately return the async task.  By default, the Cmdlet will wait for the task to complete.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -AutoLoginRedistribution &lt;Boolean&gt;<p>
Used for login balancing when logins are not distributed evenly over the Fibre Channel links (for example, when an uplink that was down becomes available).

True: Login redistribution is initiated automatically when the link stability time expires.
False: Login redistribution must be initiated manually.

This parameter is not applicable for Direct Attach Fabric Types.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -FabricType &lt;String&gt;<p>
Valid values are DirectAttach and FabricAttach. Defaults to FabricAttach

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>FabricAttach</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ImportFile &lt;String&gt;<p>
Full path and file name of a JSON formatted input file containing network definitions.

<table><tbody><tr><td>Aliases</td><td>i, import</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -LinkStabilityTime &lt;Int32&gt;<p>
The time in seconds the appliance waits before reconnecting to a link that was previously offline (Login redistribution). This interval prevents connection loss due to reconnecting to a link that is unstable (going online and offline repeatedly).

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>30</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ManagedSan &lt;Object&gt;<p>
Managed SAN Object or Name.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -MaximumBandwidth &lt;Int32&gt;<p>
Maximum amount of bandwidth to assign, specified in Mbps.  Default value is 10000.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>20000</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
Required object to provide a display name for the network being created.
If specifying the -VlanRange parameter, this will become the Nework Name Prefix (i.e. 'VLAN' will become 'VLAN-[vlanid]'.)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -PrivateNetwork &lt;Boolean&gt;<p>
Default value is FALSE.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Purpose &lt;String&gt;<p>
A description of the network's role within the logical interconnect.  Accepted values in string format are:

* General
* Management
* VMMigration
* FaultTolerance
* iSCSI

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>General</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -SmartLink &lt;Boolean&gt;<p>
Default value is TRUE.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>True</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Subnet &lt;Object&gt;<p>
An IPv4 Subnet Object that will be associated with a specific Ethernet Network and VLAN.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Type &lt;String&gt;<p>
Required value that specifies the type of Network Resource to create.  Allowed values are:

* Ethernet
* FC
* FibreChannel
* FCoE

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>Ethernet</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -TypicalBandwidth &lt;Int32&gt;<p>
Preferred amount of bandwidth to assign, specified in Mbps.  Default value is 2500.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>2500</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VLANType &lt;String&gt;<p>
The type of VLAN configuration for the Ethernet Network.  This setting is only applicable for the Uplink Set configuration, and not the Network Set it could be assigned to.  Accepted values are 
            
* Tagged
* Tunnel
* Access

Default value is Tagged.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>Tagged</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VlanId &lt;Int32&gt;<p>
The Virtual LAN (VLAN) identification number assigned to the network. The VLAN ID must be unique. The VLAN ID cannot be changed once the network has been created.

When creating an Ethernet Network on an HPE Synergy Composer, Vlan ID 1 is not a valid ID.  The allowed range is 2-4095.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VlanRange &lt;String&gt;<p>
VLAN Range of networks to create.  Can be consecutive, non-consecutive or a combination of both.

e.g. -VLANRange "10-90,94,96,200-210"

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**HPOneView.Storage.ManagedSan [System.Management.Automation.PSCustomObject]**_
 ManagedSan resource object to be assigned to a FC or FCoE Network


### Return Values

_**System.Collections.ArrayList**_
 
A custom status object or array of objects containing the following PsCustomObject keys:
 
 * Name - name of the network object attempted to be created * Status - status of the creation attempt (Failed for http error return; Complete if a task object is returned)
 * Description - Task object or Error object * Exception -  System.Management.Automation.ErrorRecord object of the error generated


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> New-HPOVNetwork -type Ethernet -name MyNetwork1 -vlanid 100 -typicalbandwidth 5000 -maximumbandwidth 7500
</pre>
Creates new Ethernet Network type, with "MyNetwork1" name, VLAN ID 100, and specifies preferred bandwidth to 5Gb/s and max to 7.5Gb/s.  Network will be created on all connected appliances.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> New-HPOVNetwork -type Ethernet -name MyNetwork1 -vlanid 100 -typicalbandwidth 5000 -maximumbandwidth 7500 -Appliance MyAppliance
</pre>
Creates new Ethernet Network type, with "MyNetwork1" name, VLAN ID 100, an dspecifies preferred bandwidth to 5Gb/s and max to 7.5Gb/s to be created on 'MyAppliance'


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> $Connection1 = Connect-HPOVMgmt MyAppliance1.domain.local Administrator MyPassword
PS C:\> $Connection2 = Connect-HPOVMgmt MyAppliance2.domain.local Administrator MyPassword
PS C:\> New-HPOVNetwork -type Ethernet -name MyNetwork1 -vlanid 100 -typicalbandwidth 5000 -maximumbandwidth 7500 -Appliance $Connection1,$Connection2

</pre>
Creates new Ethernet Network type, with 'MyNetwork1' name, VLAN ID 100, an dspecifies preferred bandwidth to 5Gb/s and max to 7.5Gb/s to be created on 'MyAppliance1' and 'MyAppliance2' using the connection objects.


 <pre> -------------------------- EXAMPLE 4 --------------------------<p>
PS C:\> 10,20,30,40,50,60 | % { New-HPOVNetwork -type Ethernet -name "VLAN $_" -vlanid $_ }
</pre>
Create multiple Ethernet Networks.


 <pre> -------------------------- EXAMPLE 5 --------------------------<p>
PS C:\> 10,20,30,40,50,60 | % { New-HPOVNetwork -type Ethernet -name "VLAN $_-A" -vlanid $_ }
PS C:\> 10,20,30,40,50,60 | % { New-HPOVNetwork -type Ethernet -name "VLAN $_-B" -vlanid $_ }

</pre>
Create Ethernet Networks for an Active/Active configuration.


 <pre> -------------------------- EXAMPLE 6 --------------------------<p>
PS C:\> New-HPOVNetwork -name "VLAN A Side" -vlanRange "10,20,30,40,50,60"
PS C:\> New-HPOVNetwork -name "VLAN B Side" -VlanRange "10,20,30,40,50,60"

</pre>
Create Ethernet Networks for an Active/Active configuration using the -VlanRange parameter.


 <pre> -------------------------- EXAMPLE 7 --------------------------<p>
PS C:\> New-HPOVNetwork -type FC -name "Fabric A" -typicalBandwidth 2000 -maximumBandwidth 4000
</pre>
Creates a new FC network type, called 'Fabric A' and preferred bandwidth is 2Gb/s and max is 4Gb/s.


 <pre> -------------------------- EXAMPLE 8 --------------------------<p>
PS C:\> New-HPOVNetwork -type FC -name "Fabric A" -typicalBandwidth 2000 -maximumBandwidth 4000 -fabricType FabricAttach -managedSAN Fabric_A
</pre>
Creates a new FC network type, called 'Fabric A', preferred bandwidth is 2Gb/s and max is 4Gb/s, and is associated with a Managed SAN Fabric.


 <pre> -------------------------- EXAMPLE 9 --------------------------<p>
PS C:\> New-HPOVNetwork -importFile "c:\OneViewInput\myNewNets.json"
</pre>
Creates the network(s) defined in the input file myNewNets.json



### Related Links

* [Get-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)
* [Set-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVNetwork)
* [Remove-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVNetwork)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## New-HPOVNetwork
<p>
Creates one or more new Ethernet or Fibre-Channel networks on the appliance.

### SYNTAX
<p>
<pre><code>New-HPOVNetwork [-Name] &lt;String&gt; [-Type] &lt;String&gt; [-VlanId] &lt;Int32&gt; [-VLANType] &lt;String&gt; [-Purpose] &lt;String&gt; [-SmartLink] &lt;Boolean&gt; [-PrivateNetwork] &lt;Boolean&gt; [-TypicalBandwidth] &lt;Int32&gt; [-MaximumBandwidth] &lt;Int32&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVNetwork [-Name] &lt;String&gt; [-VlanRange] &lt;String&gt; [-VLANType] &lt;String&gt; [-Purpose] &lt;String&gt; [-SmartLink] &lt;Boolean&gt; [-PrivateNetwork] &lt;Boolean&gt; [-TypicalBandwidth] &lt;Int32&gt; [-MaximumBandwidth] &lt;Int32&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVNetwork [-Name] &lt;String&gt; [-Type] &lt;String&gt; [-VlanId] &lt;Int32&gt; [-ManagedSan] &lt;Object&gt; [-TypicalBandwidth] &lt;Int32&gt; [-MaximumBandwidth] &lt;Int32&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVNetwork [-Name] &lt;String&gt; [-Type] &lt;String&gt; [-TypicalBandwidth] &lt;Int32&gt; [-MaximumBandwidth] &lt;Int32&gt; [-LinkStabilityTime] &lt;Int32&gt; [-AutoLoginRedistribution] &lt;Boolean&gt; [-FabricType] &lt;String&gt; [-ManagedSan] &lt;Object&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVNetwork [-ImportFile] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Create a new network resource, including its default connection type.  Network definitions can be supplied as direct Cmdlet parameters or as input from a file containing the network definition in JSON format.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -AutoLoginRedistribution &lt;Boolean&gt;<p>
Used for login balancing when logins are not distributed evenly over the Fibre Channel links (for example, when an uplink that was down becomes available).

True: Login redistribution is initiated automatically when the link stability time expires.
False: Login redistribution must be initiated manually.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -FabricType &lt;String&gt;<p>
Valid values are DirectAttach and FabricAttach. Defaults to FabricAttach

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>FabricAttach</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ImportFile &lt;String&gt;<p>
Full path and file name of a JSON formatted input file containing network definitions.

<table><tbody><tr><td>Aliases</td><td>i, import</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -LinkStabilityTime &lt;Int32&gt;<p>
The time in seconds the appliance waits before reconnecting to a link that was previously offline (Login redistribution). This interval prevents connection loss due to reconnecting to a link that is unstable (going online and offline repeatedly).

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>30</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ManagedSan &lt;Object&gt;<p>
Managed SAN Name or URI.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -MaximumBandwidth &lt;Int32&gt;<p>
Maximum amount of bandwidth to assign, specified in Mbps.  Default value is 10000.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>20000</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
Required object to provide a display name for the network being created.
If specifying the -VlanRange parameter, this will become the Nework Name Prefix (i.e. 'VLAN' will become 'VLAN-[vlanid]'.)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -PrivateNetwork &lt;Boolean&gt;<p>
Default value is FALSE.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Purpose &lt;String&gt;<p>
A description of the network's role within the logical interconnect.  Accepted values in string format are:

* General
* Management
* VMMigration
* FaultTolerance

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>General</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -SmartLink &lt;Boolean&gt;<p>
Default value is TRUE.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>True</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Type &lt;String&gt;<p>
Required value that specifies the type of Network Resource to create.  Allowed values are:

* Ethernet
* FC
* FibreChannel
* FCoE

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td>Ethernet</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -TypicalBandwidth &lt;Int32&gt;<p>
Preferred amount of bandwidth to assign, specified in Mbps.  Default value is 2500.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>2500</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VLANType &lt;String&gt;<p>
The type of VLAN configuration for the Ethernet Network.  This setting is only applicable for the Uplink Set configuration, and not the Network Set or Server Profile Connection it could be assigned to.  Accepted values are 
            
* Tagged
* Tunnel
* Access

Default value is Tagged.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td>Tagged</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VlanId &lt;Int32&gt;<p>
The Virtual LAN (VLAN) identification number assigned to the network. The VLAN ID must be unique. The VLAN ID cannot be changed once the network has been created.  The VLANID is required when specifying an Ethernet Tagged or FCoE Network resource.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VlanRange &lt;String&gt;<p>
VLAN Range of networks to create.  Can be consecutive, non-consecutive or a combination of both.

e.g. -VLANRange "10-90,94,96,200-210"

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Management.Automation.PSCustomObject**_
 ManagedSan resource object to be assigned to a Fibre Channel or FCoE Network.



### Return Values

_**System.Collections.ArrayList &lt;System.Management.Automation.PSCustomObject&gt;**_
 
A custom status object or array of objects containing the following PsCustomObject keys:
 
 * Name - name of the network object attempted to be created.
 * Status - status of the creation attempt (Failed for http error return; Complete if a task object is returned)
 * Description - Task object or Error object.
 * Exception -  System.Management.Automation.ErrorRecord object of the error generated.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> New-HPOVNetwork -type Ethernet -name MyNetwork1 -vlanid 100 -typicalbandwidth 5000 -maximumbandwidth 7500
</pre>
Creates new Ethernet Network type, with "MyNetwork1" name, VLAN ID 100, and specifies preferred bandwidth to 5Gb/s and max to 7.5Gb/s.  Network will be created on all connected appliances.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> New-HPOVNetwork -type Ethernet -name MyNetwork1 -vlanid 100 -typicalbandwidth 5000 -maximumbandwidth 7500 -Appliance MyAppliance
</pre>
Creates new Ethernet Network type, with "MyNetwork1" name, VLAN ID 100, an dspecifies preferred bandwidth to 5Gb/s and max to 7.5Gb/s to be created on 'MyAppliance'


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> $Connection1 = Connect-HPOVMgmt MyAppliance1.domain.local Administrator MyPassword
PS C:\> $Connection2 = Connect-HPOVMgmt MyAppliance2.domain.local Administrator MyPassword
PS C:\> New-HPOVNetwork -type Ethernet -name MyNetwork1 -vlanid 100 -typicalbandwidth 5000 -maximumbandwidth 7500 -Appliance $Connection1,$Connection2

</pre>
Creates new Ethernet Network type, with 'MyNetwork1' name, VLAN ID 100, an dspecifies preferred bandwidth to 5Gb/s and max to 7.5Gb/s to be created on 'MyAppliance1' and 'MyAppliance2' using the connection objects.


 <pre> -------------------------- EXAMPLE 4 --------------------------<p>
PS C:\> 10,20,30,40,50,60 | % { New-HPOVNetwork -type Ethernet -name "VLAN $_" -vlanid $_ }
</pre>
Create multiple Ethernet Networks.


 <pre> -------------------------- EXAMPLE 5 --------------------------<p>
PS C:\> 10,20,30,40,50,60 | % { New-HPOVNetwork -type Ethernet -name "VLAN $_-A" -vlanid $_ }
PS C:\> 10,20,30,40,50,60 | % { New-HPOVNetwork -type Ethernet -name "VLAN $_-B" -vlanid $_ }

</pre>
Create Ethernet Networks for an Active/Active configuration.


 <pre> -------------------------- EXAMPLE 6 --------------------------<p>
PS C:\> New-HPOVNetwork -name "VLAN A Side" -vlanRange "10,20,30,40,50,60"
PS C:\> New-HPOVNetwork -name "VLAN B Side" -VlanRange "10,20,30,40,50,60"

</pre>
Create Ethernet Networks for an Active/Active configuration using the -VlanRange parameter.


 <pre> -------------------------- EXAMPLE 7 --------------------------<p>
PS C:\> New-HPOVNetwork -type FC -name "Fabric A" -typicalBandwidth 2000 -maximumBandwidth 4000
</pre>
Creates a new FC network type, called 'Fabric A' and preferred bandwidth is 2Gb/s and max is 4Gb/s.


 <pre> -------------------------- EXAMPLE 8 --------------------------<p>
PS C:\> Get-HPOVManagedSan 'Fabric_A' | New-HPOVNetwork -type FC -name "Fabric A" -typicalBandwidth 2000 -maximumBandwidth 4000 -fabricType FabricAttach
</pre>
Creates a new FC network type, called 'Fabric A', preferred bandwidth is 2Gb/s and max is 4Gb/s, and is associated with a Managed SAN Fabric.


 <pre> -------------------------- EXAMPLE 9 --------------------------<p>
PS C:\> New-HPOVNetwork -Name 'FCOE Fabric VLAN1001' -Type FCoE -VlanId 1001
</pre>
Create an FCoE network, with default properties.


 <pre> -------------------------- EXAMPLE 10 --------------------------<p>
PS C:\> Get-HPOVManagedSan 'FCoE SAN A' | New-HPOVNetwork -Name 'FCOE Fabric VLAN1001' -Type FCoE -VlanId 1001 -TypicalBandwidth 8000
</pre>
Create an FCoE network, associated to the specified Managed SAN object.


 <pre> -------------------------- EXAMPLE 11 --------------------------<p>
PS C:\> New-HPOVNetwork -importFile "c:\OneViewInput\myNewNets.json"
</pre>
Creates the network(s) defined in the input file myNewNets.json



### Related Links

* [Get-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)
* [Set-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVNetwork)
* [Remove-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVNetwork)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

## New-HPOVNetwork
<p>
Creates one or more new Ethernet or Fibre-Channel networks on the appliance.

### SYNTAX
<p>
<pre><code>New-HPOVNetwork [-Name] &lt;Name&gt;[ [-type] &lt;type&gt;] [-vlanId] &lt;vlanId&gt;[ [-VLANType] &lt;VLANType&gt;][ [-purpose] &lt;purpose&gt;][ [-smartLink] &lt;smartLink&gt;][ [-privateNetwork] &lt;privateNetwork&gt;][ [-typicalBandwidth] &lt;typicalBandwidth&gt;][ [-maximumBandwidth] &lt;maximumBandwidth&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVNetwork [-Name] &lt;Name&gt;[ [-type] &lt;type&gt;] [-vlanRange] &lt;vlanRange&gt;[ [-purpose] &lt;purpose&gt;][ [-smartLink] &lt;smartLink&gt;][ [-privateNetwork] &lt;privateNetwork&gt;][ [-typicalBandwidth] &lt;typicalBandwidth&gt;][ [-maximumBandwidth] &lt;maximumBandwidth&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVNetwork [-Name] &lt;Name&gt; [-type] &lt;type&gt;[ [-fcUplinkBandwidth] &lt;fcUplinkBandwidth&gt;][ [-typicalBandwidth] &lt;typicalBandwidth&gt;][ [-maximumBandwidth] &lt;maximumBandwidth&gt;][ [-linkStabilityTime] &lt;linkStabilityTime&gt;][ [-autoLoginRedistribution] &lt;autoLoginRedistribution&gt;][ [-fabricType] &lt;fabricType&gt;][ [-managedSan] &lt;managedSan&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVNetwork [-importFile] &lt;importFile&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Create a new network resource, including its default connection type.  Network definitions can be supplied as direct CmdLet parameters or as input from a file containing the network definition in JSON format.


### Parameters

-Name &lt;Name&gt;<p>
Required object to provide a display name for the network being created.
If specifying the -VlanRange parameter, this will become the Nework Name Prefix (i.e. 'VLAN' will become 'VLAN-[vlanid]'.)

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -type &lt;type&gt;<p>
Required value that specifies the type of Network Resource to create.  Allowed values are:

       • Ethernet
       • FC
       • FibreChannel
       • FCoE

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>Ethernet</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -vlanId &lt;vlanId&gt;<p>
The Virtual LAN (VLAN) identification number assigned to the network. The VLAN ID must be unique. The VLAN ID cannot be changed once the network has been created.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -vlanRange &lt;vlanRange&gt;<p>
VLAN Range of networks to create.  Can be consecutive, non-consecutive or a combination of both.

e.g. -VLANRange "10-90,94,96,200-210"

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -VLANType &lt;VLANType&gt;<p>
The type of VLAN configuration for the Ethernet Network.  This setting is only applicable for the Uplink Set configuration, and not the Network Set it could be assigned to.  Accepted values are 
    
    • Tagged
    • Tunnel
    • Access

Default value is Tagged.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td>Tagged</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -purpose &lt;purpose&gt;<p>
A description of the network's role within the logical interconnect.  Accepted values in string format are:

    • General
    • Management
    • VMMigration
    • FaultTolerance

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>General</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -smartLink &lt;smartLink&gt;<p>
Optional.  Default value is TRUE.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>True</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -privateNetwork &lt;privateNetwork&gt;<p>
Optional.  Default value is FALSE.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -fcUplinkBandwidth &lt;fcUplinkBandwidth&gt;<p>
[DEPRICATED FEATURE, NOW PART OF NEW-HPOVUPLINKSET]

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -typicalBandwidth &lt;typicalBandwidth&gt;<p>
Optional.  Preferred amount of bandwidth to assign, specified in Mbps.  Default value is 2500.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>2500</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -maximumBandwidth &lt;maximumBandwidth&gt;<p>
Optional.  Maximum amount of bandwidth to assign, specified in Mbps.  Default value is 10000.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>10000</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -linkStabilityTime &lt;linkStabilityTime&gt;<p>
Optional.  The time in seconds the appliance waits before reconnecting to a link that was previously offline (Login redistribution). This interval prevents connection loss due to reconnecting to a link that is unstable (going online and offline repeatedly).

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>30</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -autoLoginRedistribution &lt;autoLoginRedistribution&gt;<p>
Optional. Used for login balancing when logins are not distributed evenly over the Fibre Channel links (for example, when an uplink that was down becomes available).

True: Login redistribution is initiated automatically when the link stability time expires.
False: Login redistribution must be initiated manually.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -fabricType &lt;fabricType&gt;<p>
Optional.  Valid values are DirectAttach and FabricAttach. Defaults to FabricAttach

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>FabricAttach</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -managedSan &lt;managedSan&gt;<p>
Optional.  Managed SAN Name or URI.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -importFile &lt;importFile&gt;<p>
Optional.  Full path and file name of a JSON formatted input file containing network definitions.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Management.Automation.PSCustomObject**_
 ManagedSan resource object to be assigned to a Fibre Channel Network.


### Return Values

_**System.Array**_
 
A custom status object or array of objects containing the following PsCustomObject keys:
 
 • name - name of the network object attempted to be created.
 • status - status of the creation attempt (Failed for http error return; Complete if a task object is returned)
 • Description - Task object or Error object.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> New-HPOVNetwork -type Ethernet -name MyNetwork1 -vlanid 100 -typicalbandwidth 5000 -maximumbandwidth 7500
</pre>
Creates new Ethernet Network type, with "MyNetwork1" name, VLAN ID 100, and specifies preferred bandwidth to 5Gb/s and max to 7.5Gb/s.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> 10,20,30,40,50,60 | % { New-HPOVNetwork -type Ethernet -name "VLAN $_" -vlanid $_ }
</pre>
Create multiple Ethernet Networks.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> 10,20,30,40,50,60 | % { New-HPOVNetwork -type Ethernet -name "VLAN $_-A" -vlanid $_ }
PS C:\> 10,20,30,40,50,60 | % { New-HPOVNetwork -type Ethernet -name "VLAN $_-B" -vlanid $_ }

</pre>
Create Ethernet Networks for an Active/Active configuration.


 <pre> -------------------------- EXAMPLE 4 --------------------------<p>
PS C:\> New-HPOVNetwork -name "VLAN A Side" -vlanRange "10,20,30,40,50,60"
PS C:\> New-HPOVNetwork -name "VLAN B Side" -VlanRange "10,20,30,40,50,60"

</pre>
Create Ethernet Networks for an Active/Active configuration using the -VlanRange parameter.


 <pre> -------------------------- EXAMPLE 5 --------------------------<p>
PS C:\> New-HPOVNetwork -type FC -name "Fabric A" -typicalBandwidth 2000 -maximumBandwidth 4000
</pre>
Creates a new FC network type, called 'Fabric A' and preferred bandwidth is 2Gb/s and max is 4Gb/s.


 <pre> -------------------------- EXAMPLE 6 --------------------------<p>
PS C:\> New-HPOVNetwork -type FC -name "Fabric A" -typicalBandwidth 2000 -maximumBandwidth 4000 -fabricType FabricAttach -managedSAN Fabric_A
</pre>
Creates a new FC network type, called 'Fabric A', preferred bandwidth is 2Gb/s and max is 4Gb/s, and is associated with a Managed SAN Fabric.


 <pre> -------------------------- EXAMPLE 7 --------------------------<p>
PS C:\> New-HPOVNetwork -importFile "c:\OneViewInput\myNewNets.json"
</pre>
Creates the network(s) defined in the input file myNewNets.json



### Related Links

* [Get-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)
* [Set-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVNetwork)
* [Remove-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVNetwork)


***
<div align=right><a href="#Top">Top</a></div>

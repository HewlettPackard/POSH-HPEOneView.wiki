:information_source: <strong>Note:</strong> This Wiki is going through a major change, and will be migrated to a new location.  If you want to preview this new documentation, please go <a href="https://hpe-docs.gitbook.io/posh-hponeview/">here</a>.
    
<a name="top"></a>
 <h4><a href="#5.00">Library Version 5.00</a></h4>
 <h4><a href="#4.20">Library Version 4.20</a></h4>
 <h4><a href="#4.10">Library Version 4.10</a></h4>
 <a name="5.00"></a>

### <u>HPE OneView 5.00 Library</u>

## Get-HPOVPowerDevice
<p>
Retrieve Power Device (iPDU) resource(s).

### Syntax
<p>
<pre><code>Get-HPOVPowerDevice [[-Name] &lt;String&gt;] [[-Type] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Description
<p>
Power delivery devices provide power to IT hardware. A typical power topology in a data center includes power delivery devices such as power feeds, breaker panels, branch circuits, and power distribution units (PDUs), as well as the load segments, outlet bars, and outlet components of these devices. Adding your power delivery devices to the appliance enables power management using thermal limits, rated capacity, and derated capacity.

This Cmdlet will retrieve the following classes of devices:

    * Intelligent Power Distribution Units (iPDUs), which the appliance can automatically discover and control.
    * Other power delivery devices that the appliance cannot discover. By manually adding these devices to the appliance, they become available for tracking, inventory, and power management purposes.

Regardless of how power delivery devices are added to the appliance, the appliance automatically generates the same types of analysis (capacity, redundancy, and configuration). For iPDUs, the appliance gathers statistical data and reports errors.

Connectivity and synchronization with the appliance

The appliance monitors the connectivity status of iPDUs. If the appliance loses connectivity with an iPDU, an alert displays until connectivity is restored. The appliance will try to resolve connectivity issues and clear the alert automatically, but if it cannot, you must resolve the issue and manually refresh the iPDU to bring it in synchronization with the appliance.

The appliance also monitors iPDU to remain synchronized with changes to hardware and power connections. However, some changes to devices made outside of the control of the appliance (from iLO or the OA, for example) may cause them to become out of synchronization with the appliance. You may have to manually refresh devices that lose synchronization with the appliance.

NOTE:  Hewlett Packard Enterprise recommends that you do not use iLO or the OA to make changes to a device. Making changes to a device from its iLO or OA could cause it to lose synchronization with the appliance.

Minimum required privileges: Read-only


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Specify one or more [HPOneView.Appliance.Connection] object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
The name of the power device resource to be returned.  All power device resources will be returned if omitted.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Type &lt;String&gt;<p>
Filter the Power Delivery Device type.  Allowed values:

	* HPIpduCore
	* HPIpduAcModule
	* LoadSegment
	* HPIpduOutletBar
	* HPIpduOutlet.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_

 



### Return Values

_**HPOneView.PowerDeliveryDevice [System.Management.Automation.PSCustomObject]**_

 

The matching power device resources

 _**System.Collections.ArrayList &lt;HPOneView.PowerDeliveryDevice&gt;**_

 

The matching power device resources



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
$powerDevices = Get-HPOVPowerDevice
</pre>
Return all the power devices managed by this appliance.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
$powerDeviceA = Get-HPOVPowerDevice -Name "iPDU_A"
</pre>
Return the power device resource with name "iPDU_A".



### Related Links

* [Add-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVPowerDevice)
* [Add-HPOVPowerDeviceConnection](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVPowerDeviceConnection)
* [New-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVPowerDevice)
* [Remove-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVPowerDevice)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="4.20"></a>

### <u>HPE OneView 4.20 Library</u>

## Get-HPOVPowerDevice
<p>
Retrieve Power Device (iPDU) resource(s).

### Syntax
<p>
<pre><code>Get-HPOVPowerDevice [[-Name] &lt;String&gt;] [[-Type] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Description
<p>
Obtain a collection of power device resources which have the specified name, and display the information about the power device.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
The name of the power device resource to be returned.  All power device resources will be returned if omitted.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Type &lt;String&gt;<p>
Filter the Power Delivery Device type.  Allowed values:

	* HPIpduCore
	* HPIpduAcModule
	* LoadSegment
	* HPIpduOutletBar
	* HPIpduOutlet.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_

 



### Return Values

_**HPOneView.PowerDeliveryDevice [System.Management.Automation.PSCustomObject]**_

 

The matching power device resources

 _**System.Collections.ArrayList &lt;HPOneView.PowerDeliveryDevice&gt;**_

 

The matching power device resources



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
$powerDevices = Get-HPOVPowerDevice
</pre>
Return all the power devices managed by this appliance.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
$powerDeviceA = Get-HPOVPowerDevice "iPDU_A"
</pre>
Return the power device resource with name "iPDU_A".



### Related Links

* [Add-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVPowerDevice)
* [Add-HPOVPowerDeviceConnection](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVPowerDeviceConnection)
* [New-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVPowerDevice)
* [Remove-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVPowerDevice)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="4.10"></a>

### <u>HPE OneView 4.10 Library</u>

## Get-HPOVPowerDevice
<p>
Retrieve Power Device (iPDU) resource(s).

### Syntax
<p>
<pre><code>Get-HPOVPowerDevice [[-Name] &lt;String&gt;] [[-Type] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Description
<p>
Obtain a collection of power device resources which have the specified name, and display the information about the power device.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
The name of the power device resource to be returned.  All power device resources will be returned if omitted.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Type &lt;String&gt;<p>
Filter the Power Delivery Device type.  Allowed values:

	* HPIpduCore
	* HPIpduAcModule
	* LoadSegment
	* HPIpduOutletBar
	* HPIpduOutlet.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_

 



### Return Values

_**HPOneView.PowerDeliveryDevice [System.Management.Automation.PSCustomObject]**_

 

The matching power device resources

 _**System.Collections.ArrayList &lt;HPOneView.PowerDeliveryDevice&gt;**_

 

The matching power device resources



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
$powerDevices = Get-HPOVPowerDevice
</pre>
Return all the power devices managed by this appliance.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
$powerDeviceA = Get-HPOVPowerDevice "iPDU_A"
</pre>
Return the power device resource with name "iPDU_A".



### Related Links

* [Add-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVPowerDevice)
* [Add-HPOVPowerDeviceConnection](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVPowerDeviceConnection)
* [New-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVPowerDevice)
* [Remove-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVPowerDevice)


***
<div align=right><a href="#Top">Top</a></div>

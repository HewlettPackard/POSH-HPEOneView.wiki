:information_source: <strong>Note:</strong> This Wiki is going through a major change, and will be migrated to a new location.  If you want to preview this new documentation, please go <a href="https://hpe-docs.gitbook.io/posh-hponeview/">here</a>.
    
<a name="top"></a>
 <h4><a href="#5.00">Library Version 5.00</a></h4>
 <a name="5.00"></a>

### <u>HPE OneView 5.00 Library</u>

## Get-HPOVDriveEnclosureInventory
<p>
Get the HPE Synergy D3940 drive enclosure inventory.

### Syntax
<p>
<pre><code>Get-HPOVDriveEnclosureInventory [[-Name] &lt;string&gt;] [[-DriveEnclosure] &lt;Object&gt;] [[-SasLogicalInterconnect] &lt;Object&gt;] [[-Count] &lt;int&gt;] [[-Available] &lt;SwitchParameter&gt;] [[-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Get-HPOVDriveEnclosureInventory [[-Name] &lt;string&gt;] [[-DriveEnclosure] &lt;Object&gt;] [[-SasLogicalInterconnect] &lt;Object&gt;] [[-Assigned] &lt;SwitchParameter&gt;] [[-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Description
<p>
Drive enclosures are hardware devices that contain a set of drive bays. A drive enclosure is installed in a device bay of an enclosure, and provides composable storage to servers. Composable storage is a group of physical drives that you can dynamically define as virtual drives. These virtual drives are called logical JBODs. A JBOD (just a bunch of disks) is a group of physical disk drives that are assigned to server hardware. Unlike a RAID configuration, a JBOD is a not redundant configuration. You can specify a RAID configuration when you create a logical JBOD.

Using this Cmdlet will get the drive inventory from the connected appliance.  Inventory can be filtered on SAS logical interconnects and SAS drive enclosures.

Privileges: Infrastructure administrator, server administrator, server profile architect, server profile administrator


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Specify one or more [HPOneView.Appliance.Connection] object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Assigned &lt;SwitchParameter&gt;<p>
Return only drives that are assigned to a Logical JBOD.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Available &lt;SwitchParameter&gt;<p>
Return drives that are available for assignment.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Count &lt;int&gt;<p>
Return a specific number of drives.  Will return in order from system inventory.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -DriveEnclosure &lt;Object&gt;<p>
Provide a drive enclosure from Get-HPOVDriveEnclosure to filter for associated drives.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;string&gt;<p>
Specify a drive name, or wild card value.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -SasLogicalInterconnect &lt;Object&gt;<p>
Provide a SAS Logical Interconnect from Get-HPOVSasLogicalInterconnect to filter for associated drives.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**HPOneView.Storage.DriveEnclosure [System.Management.Automation.PSCustomObject]**_

 Drive enclosure resource from Get-HPOVDriveEnclosure Cmdlet.



### Return Values

_**HPOneView.Storage.Drive**_

 

The drive class object from the API.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Get-HPOVDriveEnclosureInventory
</pre>
Get all drive enclosure inventory.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
Get-HPOVDriveEnclosureInventory -Assigned
</pre>
Get inventory of drives that are assigned.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
$DriveEnclosure = Get-HPOVDriveEnclosure -Name "Enclosure1, bay 1"
Get-HPOVDriveEnclosureInventory -DriveEnclosure $DriveEnclosure
</pre>
Get the drive enventory from the specified drive enclosure.


 <pre> -------------------------- EXAMPLE 4 --------------------------<p>
$SasLogicalInterconnect = Get-SasLogicalInterconnect -Name "LE1-SAS Synergy LIG-1"
Get-HPOVDriveEnclosureInventory -SasLogicalInterconnect $SasLogicalInterconnect -Available
</pre>
Get the drive enventory from the specified SAS logical interconnect.



### Related Links

* [Get-HPOVDriveEnclosure](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVDriveEnclosure)
* [Get-HPOVLogicalJBOD](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalJBOD)
* [New-HPOVLogicalJBOD](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLogicalJBOD)
* [Remove-HPOVLogicalJBOD](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLogicalJBOD)
* [Set-HPOVLogicalJBOD](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVLogicalJBOD)


***
<div align=right><a href="#Top">Top</a></div>

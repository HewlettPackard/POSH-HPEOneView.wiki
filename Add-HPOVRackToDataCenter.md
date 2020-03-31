:information_source: <strong>Note:</strong> This Wiki is no longer the source for HPE OneView PowerShell Library documentation.  The new location is <a href="https://hpe-docs.gitbook.io/posh-hponeview/">here</a>.

Please update your local offline help system using `Get-Help <ModuleName>` to dwonload the latest offline help contents.
 <h4><a href="#5.00">Library Version 5.00</a></h4>
 <h4><a href="#4.20">Library Version 4.20</a></h4>
 <h4><a href="#4.10">Library Version 4.10</a></h4>
 <a name="
"></a>

### <u>HPE OneView 
 Library</u>

## 5.00
<p>
Add-HPOVRackToDataCenter

### Syntax
<p>
<pre><code>Add-HPOVRackToDataCenter [-InputObject] &lt;Object&gt; [-DataCenter] &lt;Object&gt; [-X] &lt;Int32&gt; [-Y] &lt;Int32&gt; [[-Millimeters] &lt;SwitchParameter&gt;] [[-Rotate] &lt;Int&gt;] [[-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Description
<p>
A rack is a physical structure that contains IT equipment such as enclosures, rack managers, servers, power delivery devices, and unmanaged devices (an unmanaged device uses slots in the rack and consumes power or exhausts heat, but it is not managed by the appliance). You can manage your racks and the equipment in them by adding them to the appliance. Having your racks managed by the appliance enables you to use the appliance for space and power planning. The appliance also gathers statistical data and monitors the power and temperature of the racks it manages.

When you add an enclosure to the appliance, it automatically creates a rack and places the enclosure in it. The appliance places into the rack all enclosures connected by management link cables. When enclosures are added, the appliance places them in the rack from top to bottom. When an enclosure is placed in an Intelligent Series Rack, the enclosure slots are automatically detected. For other racks, to accurately depict the layout of your enclosures within the rack you must edit the rack to place the enclosure in the proper slots.

You can use the appliance to view and manage your rack configuration and power delivery topology. You can specify the physical dimensions of the rack (width, height, and depth), the number of U slots, and the location of each piece of equipment in the rack. You can specify the rack PDUs that provide power to the rack, and their physical position in the rack or on either side. You can also describe how the devices in the rack are connected to those PDUs.

The appliance automatically discovers the rack height and rack model for a ProLiant server with Location Discovery Services and updates the physical locations of devices when they are relocated within and between racks for c7000 enclosures.

NOTE:  When the appliance discovers Intelligent Series Racks, it sets the rack height automatically using the Intelligent Rack Location Discovery Services for c7000 enclosures. For non-intelligent racks or for empty racks, the default rack height is 42U.

After adding a rack to the appliance for management, you can add the rack to a data center to visualize the data center layout and to monitor device power and cooling data.

After the rack is under management, you can configure the power delivery topology with redundant and uninterruptible power supplies to the devices in the rack.

Minimum required privileges: Infrastructure administrator or Server administrator.

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Specify one or more [HPOneView.Appliance.Connection] object(s) or Name property value(s).

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -DataCenter &lt;Object&gt;<p>
The DataCenter object from Get-HPOVDataCenter.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>True</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -InputObject &lt;Object&gt;<p>
The Rack object from Get-HPOVRack.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>True</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Millimeters &lt;SwitchParameter&gt;<p>
If X and/or Y are in Millimeters, you must include this parameter.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Rotate &lt;Int&gt;<p>
Specify the degree rotation of the rack.
Allowed range 0 to 360

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -X &lt;Int32&gt;<p>
The X coordinate in the DC.  Value can be in US Feet or Millimeters.  If specifying Millimeters, you need to include the -Millimeters switch parameter.  Feet will be converted to Millimeters.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Y &lt;Int32&gt;<p>
The Y coordinate in the DC.  Value can be in US Feet or Millimeters.  If specifying Millimeters, you need to include the -Millimeters switch parameter.  Feet will be converted to Millimeters.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**HPOneView.Facilities.Rack [System.Management.Automation.PSCustomObject]**_

 Rack resource object from Get-HPOVRack.



### Return Values

_**HPOneView.Facilities.DataCenter [System.Management.Automation.PSCustomObject]**_

 

Updated DataCenter object with the newly added Rack resource in the contents property.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
$DC = Get-HPOVDataCenter -Name Houston_DC1 -ErrorAction Stop
$X = 10
$Y = 12
Get-HPOVRack -Name MyRack -ErrorAction Stop | Add-HPOVRackToDataCenter -DataCenter $DC -X $X -Y $Y</pre>
Add "MyRack" to "Houston_DC1" datacenter object, located at 10",12".



### Related Links

* [Get-HPOVDataCenter](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVDataCenter)
* [Get-HPOVRack](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVRack)
* [Add-HPOVResourceToRack](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVResourceToRack)
* [Online: ](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Online: )


***
<div align=right><a href="#Top">Top</a></div>
 <a name="
"></a>

### <u>HPE OneView 
 Library</u>

## 4.20
<p>
Add-HPOVRackToDataCenter

### Syntax
<p>
<pre><code>Add-HPOVRackToDataCenter [-InputObject] &lt;Object&gt; [-DataCenter] &lt;Object&gt; [[-X] &lt;Int32&gt;] [[-Y] &lt;Int32&gt;] [[-Millimeters] &lt;SwitchParameter&gt;] [[-Rotate] &lt;Int&gt;] [[-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Description
<p>
Add a rack resource to a defined DataCenter object.

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -DataCenter &lt;Object&gt;<p>
The DataCenter object from Get-HPOVDataCenter.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -InputObject &lt;Object&gt;<p>
The Rack object from Get-HPOVRack.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Millimeters &lt;SwitchParameter&gt;<p>
If X and/or Y are in Millimeters, you must include this parameter.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Rotate &lt;Int&gt;<p>
Specify the degree rotation of the rack.
Allowed range 0 to 360

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -X &lt;Int32&gt;<p>
The X coordinate in the DC.  Value can be in US Feet or Millimeters.  If specying Millimeters, you need to include the -Millimeters switch parameter.  Feet will be converted to Millimeters.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Y &lt;Int32&gt;<p>
The Y coordinate in the DC.  Value can be in US Feet or Millimeters.  If specying Millimeters, you need to include the -Millimeters switch parameter.  Feet will be converted to Millimeters.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**HPOneView.Facilities.Rack [System.Management.Automation.PSCustomObject]**_

 Rack resource object from Get-HPOVRack.



### Return Values

_**HPOneView.Facilities.DataCenter [System.Management.Automation.PSCustomObject]**_

 

Updated DataCenter object with the newly added Rack resource in the contents property.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
$DC = Get-HPOVDataCenter -Name Houston_DC1 -ErrorAction Stop
$X = 10
$Y = 12
Get-HPOVRack -Name MyRack -ErrorAction Stop | Add-HPOVRackToDataCenter -DataCenter $DC -X $X -Y $Y</pre>
Add "MyRack" to "Houston_DC1" datacenter object, located at 10",12".



### Related Links



***
<div align=right><a href="#Top">Top</a></div>
 <a name="
"></a>

### <u>HPE OneView 
 Library</u>

## 4.10
<p>
Add-HPOVRackToDataCenter

### Syntax
<p>
<pre><code>Add-HPOVRackToDataCenter [-InputObject] &lt;Object&gt; [-DataCenter] &lt;Object&gt; [[-X] &lt;Int32&gt;] [[-Y] &lt;Int32&gt;] [[-Millimeters] &lt;SwitchParameter&gt;] [[-Rotate] &lt;Int&gt;] [[-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Description
<p>
Add a rack resource to a defined DataCenter object.

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -DataCenter &lt;Object&gt;<p>
The DataCenter object from Get-HPOVDataCenter.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -InputObject &lt;Object&gt;<p>
The Rack object from Get-HPOVRack.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Millimeters &lt;SwitchParameter&gt;<p>
If X and/or Y are in Millimeters, you must include this parameter.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Rotate &lt;Int&gt;<p>
Specify the degree rotation of the rack.
Allowed range 0 to 360

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -X &lt;Int32&gt;<p>
The X coordinate in the DC.  Value can be in US Feet or Millimeters.  If specying Millimeters, you need to include the -Millimeters switch parameter.  Feet will be converted to Millimeters.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Y &lt;Int32&gt;<p>
The Y coordinate in the DC.  Value can be in US Feet or Millimeters.  If specying Millimeters, you need to include the -Millimeters switch parameter.  Feet will be converted to Millimeters.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**HPOneView.Facilities.Rack [System.Management.Automation.PSCustomObject]**_

 Rack resource object from Get-HPOVRack.



### Return Values

_**HPOneView.Facilities.DataCenter [System.Management.Automation.PSCustomObject]**_

 

Updated DataCenter object with the newly added Rack resource in the contents property.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
$DC = Get-HPOVDataCenter -Name Houston_DC1 -ErrorAction Stop
$X = 10
$Y = 12
Get-HPOVRack -Name MyRack -ErrorAction Stop | Add-HPOVRackToDataCenter -DataCenter $DC -X $X -Y $Y</pre>
Add "MyRack" to "Houston_DC1" datacenter object, located at 10",12".



### Related Links



***
<div align=right><a href="#Top">Top</a></div>

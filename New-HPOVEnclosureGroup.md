<a name="top"></a>
#### <a href="#2.00">Library Version 2.00</a>
#### <a href="#1.20">Library Version 1.20</a>
<a name="2.00"></a>
### <u>HPE OneView 2.00 Library</u>

## New-HPOVEnclosureGroup
<p>
Create an Enclosure Group.

### SYNTAX
<p>
<pre><code>New-HPOVEnclosureGroup [-Name] &lt;String&gt; [-PowerRedundantMode] &lt;String&gt; [-ConfigurationScript] &lt;String&gt;[ [-DiscoverFromEnclosure] &lt;SwitchParameter&gt;] [-OAAddress] &lt;String&gt; [-Username] &lt;String&gt; [-Password] &lt;String&gt; [-LigPrefix] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVEnclosureGroup [-Name] &lt;String&gt;[ [-LogicalInterconnectGroupMapping] &lt;Object&gt;] [-PowerRedundantMode] &lt;String&gt; [-ConfigurationScript] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVEnclosureGroup [-ImportFile] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Create a new Enclosure Group.  An existing Logical Interconnect Group must be created prior to creating an Enclosure Group.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ConfigurationScript &lt;String&gt;<p>
An Onboard Administrator CLI Script.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -DiscoverFromEnclosure &lt;SwitchParameter&gt;<p>
Use this parameter for the appliance to create an Enclosure Group and associated Logical Interconnect Group by 'discovering' the Enclosure and support interconnects.  The target Enclosure must not already be claimed by another external manager (i.e. HPE OneView), as the API will reject the request.

No Uplink Sets will be created. They will need to be added using the New-HPOVUplinkSet Cmdlet once the Logical Interconnect Group resource has been created.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ImportFile &lt;String&gt;<p>
Provide the full path and file name of the JSON file.

<table><tbody><tr><td>Aliases</td><td>i, import</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -LigPrefix &lt;String&gt;<p>
If specified, the Logical Interconnect Group that is created will be used in the '{LigPrefix} Logical Interconnect Group'.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -LogicalInterconnectGroupMapping &lt;Object&gt;<p>
Aliases [-logicalInterconnectGroupUri, -logicalInterConnectGroup]

An Enclosure Group can reference multiple Logical Interconnect Groups, once per Interconnect Bay.  If a Single Logical Interconnect Group object is provided (either via parameter variable or via Pipeline), the Logical Interconnect Group objects Logical Interconnect Bay configuration will be used.

To specify a specific Logical Interconnect Group(s) for one or more Interconnect Bays, use a Hashtable, with the Bay ID as the Key, and Logical Interconnect Group Name, URI or Object as the Value.  Example:

PS C:\> $LogicalInterConnectGroupMapping = @{ 1 = "MyLIg1"; 2 = "MyLig1"; 5 = "OtherLIG"; 6 = "OtherLIG"}

PS C:\> $MyLig1 = Get-HPOVLogicalInterconnectGroup MyLig1
PS C:\> $OtherLIG = Get-HPOVLogicalInterconnectGroup OtherLIG
PS C:\> $LogicalInterConnectGroupMapping = @{ 1 = $MyLig1; 2 = $MyLig1; 5 = $OtherLIG; 6 = $OtherLIG"

Omit this parameter to create an Enclosure Group without a Logical Interconnect Group (necessary for non-HPE Virtual Connect or HPE B22 Fabric Extender environments.

<table><tbody><tr><td>Aliases</td><td>logicalInterconnectGroupUri, logicalInterconnectGroup</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
A name for the new enclosure group.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -OAAddress &lt;String&gt;<p>
Provide the Onboard Administrator IP Address or FQDN.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Password &lt;String&gt;<p>
Provide an Onboard Administrator administrator password.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -PowerRedundantMode &lt;String&gt;<p>
The Power Redundancy Mode to set when an Enclosure is added to the appliance.

Allowed Values:

* RedundantPowerFeed - Provides N+N Power Redundancy Configuration
* RedundantPowerSupply - Provided N+1 Power Redundancy Configuration

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td>RedundantPowerFeed</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Username &lt;String&gt;<p>
Provide an Onboard Administrator administrator account.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**HPOneView.Networking.LogicalInterconnectGroup [System.Management.Automation.PSCustomObject]**_
 Single Logical Interconnect Group resource object.



### Return Values

_**HPOneView.EnclosureGroup [System.Management.Automation.PSCustomObject]**_
 The newly created enclosure group resource



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> $mylig = Get-HPOVLogicalInterconnectGroup -name "myLogicalInterconnectGroup"
PS C:\> New-HPOVEnclosureGroup -name "MyGroup" -logicalInterConnectGroup $mylig.uri

</pre>
Get the "myLogicalInterconnectGroup" object and pass it to create the "MyGroup" Enclosure Group.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> $Prodlig = Get-HPOVLogicalInterconnectGroup -name "Production LIG"
PS C:\> $DMZlig = Get-HPOVLogicalInterconnectGroup -name "DMZ LIG"
PS C:\> $ConfigurationScript = '#Configure Insight Remote Support CentralConnect
>>  ENABLE REMOTE_SUPPORT IRS 80.80.1.14 7906'
PS C:\> New-HPOVEnclosureGroup -name "Production Enclosure Group 1" -LogicalInterconnectGroupMapping @{1 = $Prodlig; 2 = $Prodlig; 5 = $DMZlig; 6 = $DMZlig} -ConfigurationScript $ConfigurationScript

</pre>
Get two different Logical Interconnect Groups, define an OA Configuration Script, then assign the LIGs to the specific Interconnect Bays for appliance 'MyAppliance1.domain.com'.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> New-HPOVEnclosureGroup -name "MyGroup" -DiscoverFromEnclosure -OAAddress MyOAIP.domain.com -Username Administrator -Password MyPassword
</pre>
Connect to the provided Onboard Administrator, detect the Interconnect Bay population to then create both a Logical Interconnect Group and associate it with the Enclosure Group being requested.


 <pre> -------------------------- EXAMPLE 4 --------------------------<p>
PS C:\> New-HPOVEnclosureGroup -name "MyGroup" -DiscoverFromEnclosure -OAAddress MyOAIP.domain.com -Username Administrator -Password MyPassword -LigPrefix 'My LIG Policy'
</pre>
Connect to the provided Onboard Administrator, detect the Interconnect Bay population to then create both a Logical Interconnect Group ('My LIG Policy') and associate it with the Enclosure Group being requested.



### Related Links

* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnectGroup)
* [New-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLogicalInterconnectGroup)
* [Get-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosureGroup)


***
<div align=right><a href="#Top">Top</a></div>

<a name="1.20"></a>
### <u>HPE OneView 1.20 Library</u>

## New-HPOVEnclosureGroup
<p>
Create an Enclosure Group.

### SYNTAX
<p>
<pre><code>New-HPOVEnclosureGroup [-name] &lt;name&gt; [-logicalInterconnectGroup] &lt;logicalInterconnectGroup&gt;[ [-interconnectBayMappingCount] &lt;interconnectBayMappingCount&gt;][ [-configurationScript] &lt;configurationScript&gt;][ [-stackingMode] &lt;stackingMode&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Create a new Enclosure Group.  An existing Logical Interconnect Group must be created prior to creating an Enclosure Group.


### Parameters

-name &lt;name&gt;<p>
A name for the new enclosure group.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -logicalInterconnectGroup &lt;logicalInterconnectGroup&gt;<p>
Aliases [-logicalInterconnectGroupUri]
The Logical Interconnect Group NAme, URI or resource object.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -interconnectBayMappingCount &lt;interconnectBayMappingCount&gt;<p>
The total number of interconnect bays to map to the logical interconnect group.  If omitted, it will default to 8.  For c7000 Enclosures, this value cannot be lower than 8.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td>8</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -configurationScript &lt;configurationScript&gt;<p>


<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>4</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -stackingMode &lt;stackingMode&gt;<p>
The stacking mode of the enclosure group.  Enclosure mode is currently the only supported mode.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>5</td></tr><tr><td>Default value</td><td>Enclosure</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Management.Automation.PSCustomObject**_
 Logical Interconnect Group resource object


### Return Values

_**System.Management.Automation.PSCustomObject**_
 The newly created enclosure group resource



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> $mylig = Get-HPOVLogicalInterconnectGroup -name "myLogicalInterconnectGroup"
PS C:\> New-HPOVEnclosureGroup -name "MyGroup" -logicalInterConnectGroup $mylig.uri

</pre>
Get the "myLogicalInterconnectGroup" object and pass it to create the "MyGroup" Enclosure Group.



### Related Links

* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnectGroup)
* [New-HPOVLOgicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLOgicalInterconnectGroup)
* [Get-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosureGroup)


***
<div align=right><a href="#Top">Top</a></div>


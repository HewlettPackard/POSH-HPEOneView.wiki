<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

New-HPOVEnclosureGroup

#### SYNOPSIS

Create an Enclosure Group.

#### SYNTAX

<pre><code> New-HPOVEnclosureGroup [-Name] &lt;String&gt; [-DiscoverFromEnclosure] &lt;SwitchParameter&gt; [-Username] &lt;String&gt; [[-Password] &lt;String&gt;] [-ApplianceConnection] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVEnclosureGroup [-Name] &lt;String&gt; [-LogicalInterconnectGroupMapping] &lt;Object&gt; [[-PowerRedundantMode] &lt;String&gt;] [[-ConfigurationScript] &lt;String&gt;] [-ApplianceConnection] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVEnclosureGroup [-ApplianceConnection] &lt;Object&gt; [-ImportFile] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Create a new Enclosure Group.  An existing Logical Interconnect Group must be created prior to creating an Enclosure Group.

#### PARAMETERS


`-Name <String>`

	A name for the new enclosure group. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>1</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-LogicalInterconnectGroupMapping <Object>`

	Aliases [-logicalInterconnectGroupUri, -logicalInterConnectGroup] 

  
 An Enclosure Group can reference multiple Logical Interconnect Groups, once per Interconnect Bay.  If a Single Logical Interconnect Group object is provided (either via parameter variable or via Pipeline), the Logical Interconnect Group objects Logical Interconnect Bay configuration will be used. 
  
 To specify a specific Logical Interconnect Group(s) for one or more Interconnect Bays, use a Hashtable, with the Bay ID as the Key, and Logical Interconnect Group Name, URI or Object as the Value.  Example: 
  
 PS C:\> $LogicalInterConnectGroupMapping = @{ 1 = "MyLIg1"; 2 = "MyLig1"; 5 = "OtherLIG"; 6 = "OtherLIG"} 
  
 PS C:\> $MyLig1 = Get-HPOVLogicalInterconnectGroup MyLig1 
 PS C:\> $OtherLIG = Get-HPOVLogicalInterconnectGroup OtherLIG 
 PS C:\> $LogicalInterConnectGroupMapping = @{ 1 = $MyLig1; 2 = $MyLig1; 5 = $OtherLIG; 6 = $OtherLIG" 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-PowerRedundantMode [<String>]`

	The Power Redundancy Mode to set when an Enclosure is added to the appliance. 

  
 Allowed Values: 
  
 * RedundantPowerFeed - Provides N+N Power Redundancy Configuration 
 * RedundantPowerSupply - Provided N+1 Power Redundancy Configuration 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>3</td></tr>
<tr>
<td>Default value</td>
<td>RedundantPowerFeed </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ConfigurationScript [<String>]`

	An Onboard Administrator CLI Script. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-DiscoverFromEnclosure <SwitchParameter>`

	 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Username <String>`

	 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Password [<String>]`

	 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ApplianceConnection <Object>`

	Aliases [-Appliance] 

  
 Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used. 
  
 Default Value: ${Global:ConnectSessions} | ? Default 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>(${Global:ConnectedSessions} | ? Default) </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ImportFile <String>`

	 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**HPOneView.Networking.LogicalInterconnectGroup [System.Management.Automation.PSCustomObject]**_
 <p> Single Logical Interconnect Group resource object.
 <p>

#### OUTPUTS
_**HPOneView.EnclosureGroup [System.Management.Automation.PSCustomObject]**_
 <p> The newly created enclosure group resource
 <p>
#### RELATED LINKS

* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnectGroup) 
* [New-HPOVLOgicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLOgicalInterconnectGroup) 
* [Get-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosureGroup)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $mylig = Get-HPOVLogicalInterconnectGroup -name "myLogicalInterconnectGroup"
PS C:\> New-HPOVEnclosureGroup -name "MyGroup" -logicalInterConnectGroup $mylig.uri


</pre>
Get the "myLogicalInterconnectGroup" object and pass it to create the "MyGroup" Enclosure Group.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $Prodlig = Get-HPOVLogicalInterconnectGroup -name "Production LIG"
PS C:\> $DMZlig = Get-HPOVLogicalInterconnectGroup -name "DMZ LIG"
PS C:\> $ConfigurationScript = '#Configure Insight Remote Support CentralConnect
>>  ENABLE REMOTE_SUPPORT IRS 80.80.1.14 7906'
PS C:\> New-HPOVEnclosureGroup -name "Production Enclosure Group 1" -LogicalInterconnectGroupMapping @{1 = $Prodlig; 2 = $Prodlig; 5 = $DMZlig; 6 = $DMZlig} -ConfigurationScript $ConfigurationScript


</pre>
Get two different Logical Interconnect Groups, define an OA Configuration Script, then assign the LIGs to the specific Interconnect Bays for appliance 'MyAppliance1.domain.com'.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

New-HPOVEnclosureGroup

#### SYNOPSIS

Create an Enclosure Group.

#### SYNTAX

<pre><code> New-HPOVEnclosureGroup [-name] &lt;String&gt; [-logicalInterconnectGroup] &lt;Object&gt; [[-interconnectBayMappingCount] &lt;String&gt;] [[-configurationScript] &lt;String&gt;] [[-stackingMode] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Create a new Enclosure Group.  An existing Logical Interconnect Group must be created prior to creating an Enclosure Group.

#### PARAMETERS


`-name <String>`

	A name for the new enclosure group. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>1</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-logicalInterconnectGroup <Object>`

	Aliases [-logicalInterconnectGroupUri] 

 The Logical Interconnect Group NAme, URI or resource object. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-interconnectBayMappingCount [<String>]`

	The total number of interconnect bays to map to the logical interconnect group.  If omitted, it will default to 8.  For c7000 Enclosures, this value cannot be lower than 8. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>3</td></tr>
<tr>
<td>Default value</td>
<td>8 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-configurationScript [<String>]`

	 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-stackingMode [<String>]`

	The stacking mode of the enclosure group.  Enclosure mode is currently the only supported mode. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>5</td></tr>
<tr>
<td>Default value</td>
<td>Enclosure </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Logical Interconnect Group resource object
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> The newly created enclosure group resource
 <p>
#### RELATED LINKS

* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnectGroup) 
* [New-HPOVLOgicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLOgicalInterconnectGroup) 
* [Get-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosureGroup)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $mylig = Get-HPOVLogicalInterconnectGroup -name "myLogicalInterconnectGroup"
PS C:\> New-HPOVEnclosureGroup -name "MyGroup" -logicalInterConnectGroup $mylig.uri


</pre>
Get the "myLogicalInterconnectGroup" object and pass it to create the "MyGroup" Enclosure Group.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

New-HPOVEnclosureGroup

#### SYNOPSIS

Create an Enclosure Group.

#### SYNTAX

<pre><code> New-HPOVEnclosureGroup [-name] &lt;String&gt; [-logicalInterconnectGroup] &lt;Object&gt; [[-interconnectBayMappingCount] &lt;String&gt;] [[-configurationScript] &lt;String&gt;] [[-stackingMode] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Create a new Enclosure Group.  An existing Logical Interconnect Group must be created prior to creating an Enclosure Group.

#### PARAMETERS


`-name <String>`

	A name for the new enclosure group. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>1</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-logicalInterconnectGroup <Object>`

	Aliases [-logicalInterconnectGroupUri] 

 The Logical Interconnect Group NAme, URI or resource object. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-interconnectBayMappingCount [<String>]`

	The total number of interconnect bays to map to the logical interconnect group.  If omitted, it will default to 8.  For c7000 Enclosures, this value cannot be lower than 8. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>3</td></tr>
<tr>
<td>Default value</td>
<td>8 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-configurationScript [<String>]`

	 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-stackingMode [<String>]`

	The stacking mode of the enclosure group.  Enclosure mode is the only currently supported mode. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>5</td></tr>
<tr>
<td>Default value</td>
<td>Enclosure </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Logical Interconnect Group resource object
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> The newly created enclosure group resource
 <p>
#### RELATED LINKS

* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnectGroup) 
* [New-HPOVLOgicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLOgicalInterconnectGroup) 
* [Get-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosureGroup)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $mylig = Get-HPOVLogicalInterconnectGroup -name "myLogicalInterconnectGroup"
PS C:\> New-HPOVEnclosureGroup -name "MyGroup" -logicalInterConnectGroup $mylig.uri


</pre>
Get the "myLogicalInterconnectGroup" object and pass it to create the "MyGroup" Enclosure Group.

            
            

***
<div align=right><a href="#Top">Top</a></div>



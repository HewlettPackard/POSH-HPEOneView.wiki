
<a name="top"></a>

#### <a href="#110">Library Version 1.10</a>
#### <a href="#120">Library Version 1.20</a>

<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

New-HPOVEnclosureGroup

#### SYNOPSIS

Create an Enclosure Group.

#### SYNTAX

<pre><code>New-HPOVEnclosureGroup [-name] &lt;String&gt; [-logicalInterconnectGroup] &lt;Object&gt; [[-interconnectBayMappingCount] &lt;String&gt;] [[-configurationScript] &lt;String&gt;] [[-stackingMode] &lt;String&gt;] [&lt;CommonParameters&gt;]</code></pre>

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

_System.Management.Automation.PSCustomObject_

    Logical Interconnect Group resource object

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

The newly created enclosure group resource


#### RELATED LINKS

* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLogicalInterconnectGroup) 
* [New-HPOVLOgicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLOgicalInterconnectGroup) 
* [Get-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVEnclosureGroup)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $mylig = Get-HPOVLogicalInterconnectGroup -name "myLogicalInterconnectGroup"
PS C:\> New-HPOVEnclosureGroup -name "MyGroup" -logicalInterConnectGroup $mylig.uri


</pre>
Get the "myLogicalInterconnectGroup" object and pass it to create the "MyGroup" Enclosure Group.

            
            
***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

New-HPOVEnclosureGroup

#### SYNOPSIS

Create an Enclosure Group.

#### SYNTAX

<pre><code>New-HPOVEnclosureGroup [-name] &lt;String&gt; [-logicalInterconnectGroup] &lt;Object&gt; [[-interconnectBayMappingCount] &lt;String&gt;] [[-configurationScript] &lt;String&gt;] [[-stackingMode] &lt;String&gt;] [&lt;CommonParameters&gt;]</code></pre>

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

_System.Management.Automation.PSCustomObject_

    Logical Interconnect Group resource object

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

The newly created enclosure group resource


#### RELATED LINKS

* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLogicalInterconnectGroup) 
* [New-HPOVLOgicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLOgicalInterconnectGroup) 
* [Get-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVEnclosureGroup)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $mylig = Get-HPOVLogicalInterconnectGroup -name "myLogicalInterconnectGroup"
PS C:\> New-HPOVEnclosureGroup -name "MyGroup" -logicalInterConnectGroup $mylig.uri


</pre>
Get the "myLogicalInterconnectGroup" object and pass it to create the "MyGroup" Enclosure Group.

            
            
***
<div align=right><a href="#Top">Top</a></div>



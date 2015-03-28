
<a name="top"></a>

#### <a href="#110">Library Version 1.10</a>
#### <a href="#120">Library Version 1.20</a>

<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Show-HPOVFirmwareReport

#### SYNOPSIS

Generate firmware report

#### SYNTAX

<pre><code>Show-HPOVFirmwareReport [-Resource] &lt;String&gt; [[-Name] &lt;String&gt;] [[-Baseline] &lt;Object&gt;] [[-Export] &lt;SwitchParameter&gt;] [[-Location] &lt;String&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Generate firmware report

#### PARAMETERS

`-Resource <String>`

The managed resource type to generate the report for.  Accepted values are: 

  
 * EG (Enclosure Group) 
 * Enclosure 
 * Server 
 * Interconnect 
  
 By specifying an Enclosure Group, all associated Enclosures will be included in the report. 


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

 `-Name [<String>]`

Name or Array of Names of the resource.  If omitted, all resources will be returned. 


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
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-Baseline [<Object>]`

Name of the Firmware Baseline to report against what's installed. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-Export [<SwitchParameter>]`

 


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
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-Location [<String>]`

 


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
<td>(get-location).Path </td></tr>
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

    Firmware Baseline Object 
_System.String_

    Firmware Baseline Name

#### OUTPUTS

_System.Object_

Firmware report.


#### RELATED LINKS

* [Get-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVEnclosure) 
* [Get-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVServer)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Show-HPOVFirmwareReport

</pre>
Display a firmware report of all available resources currently managed by the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Show-HPOVFirmwareReport -Resource Enclosure -name "Encl1"

</pre>
Display a firmware report of the 'Encl1' Enclosure resource, and components (servers, interconnects and Onboard Administrators) currently managed by the appliance.

            
            
***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Show-HPOVFirmwareReport

#### SYNOPSIS

Generate firmware report

#### SYNTAX

<pre><code>Show-HPOVFirmwareReport [-Resource] &lt;String&gt; [[-Name] &lt;String&gt;] [[-Baseline] &lt;Object&gt;] [[-Export] &lt;SwitchParameter&gt;] [[-Location] &lt;String&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Generate firmware report

#### PARAMETERS

`-Resource <String>`

The managed resource type to generate the report for.  Accepted values are: 

  
 * EG (Enclosure Group) 
 * Enclosure 
 * Server 
 * Interconnect 
  
 By specifying an Enclosure Group, all associated Enclosures will be included in the report. 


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

 `-Name [<String>]`

Name or Array of Names of the resource.  If omitted, all resources will be returned. 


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
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-Baseline [<Object>]`

Name of the Firmware Baseline to report against what's installed. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-Export [<SwitchParameter>]`

 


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
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-Location [<String>]`

 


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
<td>(get-location).Path </td></tr>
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

    Firmware Baseline Object 
_System.String_

    Firmware Baseline Name

#### OUTPUTS

_System.Object_

Firmware report.


#### RELATED LINKS

* [Get-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVEnclosure) 
* [Get-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVServer)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Show-HPOVFirmwareReport -EG 'Production EG'

</pre>
Display a firmware report of all associated enclosures to 'Production EG' Enclosure Group currently managed by the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Show-HPOVFirmwareReport -Resource Enclosure -name "Encl1"

</pre>
Display a firmware report of the 'Encl1' Enclosure resource, and components (servers, interconnects and Onboard Administrators) currently managed by the appliance.

            
            
***
<div align=right><a href="#Top">Top</a></div>



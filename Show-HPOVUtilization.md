<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Show-HPOVUtilization

#### SYNOPSIS

Report server hardware Utilization.

#### SYNTAX

<pre><code> Show-HPOVUtilization [-Resource] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Use this Cmdlet to retrieve the utilization stats of a Server Hardware resource.  Collecting server utilization data requires an iLO Advanced license to be present on the managed server resource.  HPE OneView collects the following utilization data:

* CPU
* Power
* Thermal

#### PARAMETERS


`-Resource <Object>`

	The managed resource Object to generate the report for.  Accepted object types are: 

  
 * Server Hardware 
 * Server Profile 
  
 E.g. Get-HPOVServer 'Enclosure 1, Bay 1' | Show-HPOVFirmwareReport 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Firmware Baseline Object
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Resource object to generate Firmware Report for.
 
 E.g. Get-HPOVEnclosureGroup 'My EG1' | Show-HPOVFirmwareReport
 <p>

#### OUTPUTS
_**System.Collection.ArrayList<HPOneView.FirmwareReport>**_
 <p> Firmware report.
 <p> _**CSV File**_
 <p> When using the Export paramter, a CSV file is created.
 <p>
#### RELATED LINKS

* [Get-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosureGroup) 
* [Get-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosure) 
* [Get-HPOVInterconnect] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVInterconnect) 
* [Get-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServer)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVEnclosureGroup 'Production EG' | Show-HPOVFirmwareReport

</pre>
Display a firmware report of all associated Logical Enclosures/Enclosures to 'Production EG' Enclosure Group currently managed by the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVEnclosure Encl1 | Show-HPOVFirmwareReport

</pre>
Display a firmware report of the 'Encl1' Enclosure resource, and components (servers, interconnects and Onboard Administrators) currently managed by the appliance.

            
            

***
<div align=right><a href="#Top">Top</a></div>



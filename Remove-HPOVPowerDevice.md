<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Remove-HPOVPowerDevice

#### SYNOPSIS

Remove power device (iPDU)

#### SYNTAX
<pre><code>
Remove-HPOVPowerDevice [-powerDevice] &lt;Object&gt; [[-force] &lt;SwitchParameter&gt;] [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]
</code></pre>

#### DESCRIPTION
Removes a power device (iPDU) from appliance management.

#### PARAMETERS
`-powerDevice <Object>`

The Power Device object(s), name(s) or uri(s) to be removed from management. 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-force [<SwitchParameter>]`

Set to $true to force-remove the power device. 

 Force-removing will succeed even when there are connectivity issues or resource errors. 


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

 `-WhatIf [<SwitchParameter>]`

 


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

 `-Confirm [<SwitchParameter>]`

 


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

 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_System.Management.Automation.PSCustomObject_

        Power Device (iPDU) Resource Object.

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

        Async remove task.

    

#### RELATED LINKS

* [Get-HPOVPowerDevice] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVPowerDevice) 
* [Add-HPOVPowerDevice] (https://github.com/HewlettPackard/POSH-HPOneView/Add-HPOVPowerDevice) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/Wait-HPOVTaskComplete)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $task = Remove-HPOVPowerDevice -powerDevice "iPDU16"
PS C:\> Wait-HPOVTaskComplete $task.uri
                

</pre></code>
Remove the power device specifed by name. Wait for remove to complete.
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $ipdu = Get-HPOVPowerDevice -name "iPDU24"
PS C:\> Remove-HPOVPowerDevice $ipdu -force -confirm:$false


</pre></code>
Force-Remove the profile specifed by $ipdu. Disable confirmation prompt.
 
<pre><code>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVPowerDevice | Remove-HPOVPowerDevice

</pre></code>
Search for all power devices and remove them from appliance.

            
            
***
<div align=right><a href="#Top">Top</a></div>


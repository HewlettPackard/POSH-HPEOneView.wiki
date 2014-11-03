<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Remove-HPOVEnclosureGroup

#### SYNOPSIS

Remove an enclosure group.

#### SYNTAX
<pre><code>
Remove-HPOVEnclosureGroup [-enclosureGroup] &lt;Object&gt; [[-force] &lt;SwitchParameter&gt;] [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]
</code></pre>

#### DESCRIPTION
Deletes an enclosure group from the appliance.
An enclosure group cannot be deleted if any enclosures are currently part of that enclosure group.

#### PARAMETERS
`-enclosureGroup <Object>`

The Enclosure Group object(s), name(s) or uri(s) to be removed from management. 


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

 `-force [<SwitchParameter>]`

 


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

_System.Array_

    Collection of Enclousre Resource Objects 
_System.Management.Automation.PSCustomObject_

    Single Enclosure Resource Object.

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

        Async removal Task.

    

#### RELATED LINKS

* [Get-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVEnclosureGroup) 
* [New-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVEnclosureGroup) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/Wait-HPOVTaskComplete)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $task = Remove-HPOVEnclosureGroup -enclosureGroup "My-EG" -force

</pre></code>
Force-remove the enclosure group specifed by name. Wait for remove to complete.
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $eg = Get-HPOVEnclosureGroup -name "My-EG"
PS C:\> Remove-HPOVEnclosureGroup $enclosureGroup -confirm:$false


</pre></code>
Remove the enclosure group specifed by $eg. Disable confirmation prompt.
 
<pre><code>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVEnclosureGroup | Remove-HPOVEnclosureGroup

</pre></code>
Search for all enclosure groups and remove them from appliance.

            
            
***
<div align=right><a href="#Top">Top</a></div>


<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Remove-HPOVNetwork

#### SYNOPSIS

Delete network from appliance configuration.

#### SYNTAX
<pre><code>
Remove-HPOVNetwork [-network] &lt;Object&gt; [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]
</code></pre>

#### DESCRIPTION
Delete a network and its corresponding default connection type.

#### PARAMETERS
`-network <Object>`

Aliases [-name, -uri] 

   The network object(s), name(s) or URI(s) to be deleted. 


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

_System.String_

    Network Name or URI 
_System.Management.Automation.PSCustomObject_

    Network Resource Object

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

    Async Removal task.

    

#### RELATED LINKS

* [Get-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVNetwork) 
* [New-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVNetwork) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/Wait-HPOVTaskComplete)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $task = Remove-HPOVNetwork -network "yellow"
PS C:\> Wait-HPOVTaskComplete $task.uri


</pre></code>
Remove the network specifed by name.  Wait for remove to complete.
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $Net = Get-HPOVNetwork -name "yellow"
PS C:\> Remove-HPOVNetwork -network $net -confirm:$false


</pre></code>
Remove the network specifed by $net, and do not prompt for confirmation.
 
<pre><code>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVNetwork | Remove-HPOVNetwork

</pre></code>
Search for all networks and remove them from appliance.

            
            
***
<div align=right><a href="#Top">Top</a></div>


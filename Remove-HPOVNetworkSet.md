<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Remove-HPOVNetworkSet

#### SYNOPSIS

Remove a network set.

#### SYNTAX
<pre><code>
Remove-HPOVNetworkSet [-networkSet] &lt;Object&gt; [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]
</code></pre>

#### DESCRIPTION
Delete a network set and its corresponding default connection type.

#### PARAMETERS
`-networkSet <Object>`

Aliases [-name, -uri] 

   The network set object(s), name(s) or uri(s) to be deleted. 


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

_System.Name_

    Network Set Name or URI 
_System.Management.Automation.PSCustomObject_

    Network Set resource object

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

    Removal task.

    

#### RELATED LINKS

* [Get-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVNetworkSet) 
* [New-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVNetworkSet) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/Wait-HPOVTaskComplete)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $task = Remove-HPOVNetworkSet -networkSet "MyNetSet"
PS C:\> Wait-HPOVTaskComplete $task.uri


</pre></code>
Remove the network set specifed by name.  Wait for remove to complete.
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $netSet = Get-HPOVNetworkSet -name "MyNetSet"
PS C:\> Remove-HPOVNetwork -networkSet $netSet


</pre></code>
Remove the network specifed by $netSet.
 
<pre><code>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVNetworkSet | Remove-HPOVNetworkSet

</pre></code>
Search for all network sets and remove them from appliance.

            
            
***
<div align=right><a href="#Top">Top</a></div>


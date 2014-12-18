
<a name="top"></a>

#### <a href="#110">Library Version 1.10</a>
#### <a href="#120">Library Version 1.20</a>

<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Remove-HPOVStorageVolumeTemplate

#### SYNOPSIS

Delete storage volume template(s) from appliance configuration.

#### SYNTAX

<pre><code>Remove-HPOVStorageVolumeTemplate [-templateName] &lt;Object&gt; [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Delete one or more storage volume templates from the appliance configuration.

#### PARAMETERS

`-templateName <Object>`

Aliases [-name, -uri] 

 The Storage Volume Template object(s), name(s) or URI(s) to be deleted. 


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

    Storage Volume Name or URI 
_System.Management.Automation.PSCustomObject_

    Storage Volume Template resource object 
_System.Array_

    Multiple Storage Volume Template resources

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

Removal async task.


#### RELATED LINKS

* [Get-HPOVStoragePoolTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVStoragePoolTemplate) 
* [New-HPOVStoragePoolTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVStoragePoolTemplate) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/Wait-HPOVTaskComplete)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $task = Remove-HPOVStorageVolumeTemplate -storagePool "yellow"
PS C:\> Wait-HPOVTaskComplete $task.uri


</pre>
Remove the storage volume template specifed by name.  Wait for remove to complete.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $svt = Get-HPOVStorageVolumeTemplate -name "yellow"
PS C:\> REMOVE-HPOVStorageVolumeTemplate -name $svt -confirm:$false


</pre>
Remove the network specifed by $svt, and do not prompt for confirmation.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVStoragVolumeTemplate | Remove-HPOVStorageVolumeTemplate

</pre>
Search for all storage volume templates and remove them from appliance.

            
            
***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Remove-HPOVStorageVolumeTemplate

#### SYNOPSIS

Delete storage volume template(s) from appliance configuration.

#### SYNTAX

<pre><code>Remove-HPOVStorageVolumeTemplate [-templateName] &lt;Object&gt; [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Delete one or more storage volume templates from the appliance configuration.

#### PARAMETERS

`-templateName <Object>`

Aliases [-name, -uri] 

    The Storage Volume Template object(s), name(s) or URI(s) to be deleted. 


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

    Storage Volume Name or URI 
_System.Management.Automation.PSCustomObject_

    Storage Volume Template resource object 
_System.Array_

    Multiple Storage Volume Template resources

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

Removal async task.


#### RELATED LINKS

* [Get-HPOVStoragePoolTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVStoragePoolTemplate) 
* [New-HPOVStoragePoolTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVStoragePoolTemplate) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/Wait-HPOVTaskComplete)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $task = Remove-HPOVStorageVolumeTemplate -storagePool "yellow"
PS C:\> Wait-HPOVTaskComplete $task.uri

</pre>
Remove the storage volume template specifed by name.  Wait for remove to complete.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $svt = Get-HPOVStorageVolumeTemplate -name "yellow"
PS C:\> REMOVE-HPOVStorageVolumeTemplate -name $svt -confirm:$false

</pre>
Remove the network specifed by $svt, and do not prompt for confirmation.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVStoragVolumeTemplate | Remove-HPOVStorageVolumeTemplate

</pre>
Search for all storage volume templates and remove them from appliance.

            
            
***
<div align=right><a href="#Top">Top</a></div>



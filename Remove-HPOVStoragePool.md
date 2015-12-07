<a name="top"></a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Remove-HPOVStoragePool

#### SYNOPSIS

Delete storage pool resource(s).

#### SYNTAX

<pre><code>Remove-HPOVStoragePool  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code>Remove-HPOVStoragePool  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Delete one or more storage pools from the appliance configuration.

#### PARAMETERS


`-storagePool <Object>`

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


`-storageSystem <Object>`

	Aliases [-storage] 

 Optional. Provide the Storage System Name, URI or Object when the StoragePool name is not unique. 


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

_System.String_

    Single Storage Pool resource name. 
_System.Management.Automation.PSCustomObject_

    Single Storage Pool resource, typically retrieved with Get-HPOVStoragePool.

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

Removal task.


#### RELATED LINKS

* [Get-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVStoragePool) 
* [Add-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/Add-HPOVStoragePool) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $task = Remove-HPOVStoragePool -storagePool "yellow"
PS C:\> Wait-HPOVTaskComplete $task.uri


</pre>
Remove the storage pool specifed by name.  Wait for remove to complete.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $pool = Get-HPOVStoragePool -name "yellow"
PS C:\> REMOVE-HPOVSTORAGEPOOL -storagePool $pool -confirm:$false


</pre>
Remove the network specifed by $pool, and do not prompt for confirmation.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVStoragePool | Remove-HPOVStoragePool

</pre>
Search for all storage pools and remove them from appliance.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Wait-HPOVTaskStart

#### SYNOPSIS

Wait for a task to start.

#### SYNTAX

<pre><code>Wait-HPOVTaskStart  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Wait for the given task to "start" (get beyond validation phase) or timeout

#### PARAMETERS


`-task <Object>`

	Aliases [-taskuri] 

 The uri or object of the task resource to wait for. 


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


`-timeout [<TimeSpan>]`

	The time or object to wait for the task to start.  Default is to wait for 20 minutes. 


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
<td>$script:defaultTimeout </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

Task completion or error message.


#### RELATED LINKS

* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/Wait-HPOVTaskComplete) 
* [Get-HPOVTask] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVTask)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Wait-HPOVTaskstart /rest/tasks/F08EE040-DBA7-4806-BB62-993DD0CB4250

</pre>
Wait for task to start

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="top"></a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Remove-HPOVStorageSystem

#### SYNOPSIS

Remove a Storage System

#### SYNTAX

<pre><code>Remove-HPOVStorageSystem  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will assist with removing a discovered and managed storage system from the appliance.

#### PARAMETERS


`-storageSystem <Object>`

	REQUIRED. Name or URI of the managed storage system. 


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

	OPTIONAL. Switch to force removal of a storage system the appliance can no longer communicate with. 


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

_System.String_

    Storage System Name or URI 
_System.Management.Automation.PSCustomObject_

    Storage System resource object 
_System.Array_

    Collections of Storage System resource objects

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

Async Task


#### RELATED LINKS

* [Get-HPOVStorageSystem] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVStorageSystem) 
* [Add-HPOVStorageSystem] (https://github.com/HewlettPackard/POSH-HPOneView/Add-HPOVStorageSystem) 
* [Get-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVStoragePool) 
* [Add-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/Add-HPOVStoragePool) 
* [Remove-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVStoragePool) 
* [Get-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVStorageVolumeTemplate) 
* [New-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVStorageVolumeTemplate) 
* [Remove-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVStorageVolumeTemplate)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Remove-HPOVStorageSystem HP3PAR_2

</pre>
Remove 'HP3PAR_2' storage system from the appliance.

            
            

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



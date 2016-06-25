<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Remove-HPOVStorageVolumeSnapshot

#### SYNOPSIS

Remove storage volume snapshot resource(s).

#### SYNTAX

<pre><code> Remove-HPOVStorageVolumeSnapshot [-Snapshot] &lt;Object&gt; [[-ApplianceConnection] &lt;Object&gt;] [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will remove a storage volume snapshot from a storage volume resource object.  Removal of a snapshot is a destructive operation of the snapshot only.

#### PARAMETERS


`-Snapshot <Object>`

	Provide the snapshot resource object to remove from the appliance. 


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


`-ApplianceConnection [<Object>]`

	Aliases [-Appliance] 

  
 Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used. 
  
 Default Value: ${Global:ConnectSessions} | ? Default 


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
<td>(${Global:ConnectedSessions} | ? Default) </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByPropertyName)</td></tr>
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
_**HPOneView.Storage.VolumeSnapshot [System.Management.Automation.PSCustomObject]**_
 <p> Storage Volume Snapshot resource.
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async create task resource
 <p> _**System.Collections.ArrayList <HPOneView.Appliance.TaskResource>**_
 <p> Multiple task resources.
 <p>
#### RELATED LINKS

* [Get-HPOVStorageVolumeSnapshot] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageVolumeSnapshot) 
* [New-HPOVStorageVolumeSnapshot] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVStorageVolumeSnapshot) 
* [ConvertTo-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/ConvertTo-HPOVStorageVolume) 
* [Get-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageVolume) 
* [New-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVStorageVolume) 
* [Add-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVStorageVolume) 
* [Remove-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStorageVolume) 
* [Get-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageVolumeTemplate) 
* [New-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVStorageVolumeTemplate) 
* [Get-HPOVStorageVolumeTemplatePolicy] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageVolumeTemplatePolicy) 
* [Set-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVStorageVolumeTemplate) 
* [Get-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStoragePool) 
* [Add-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVStoragePool)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $Snapshots = Get-HPOVStorageVolume 'Volume 1' | Get-HPOVStorageVolumeSnapshot
PS C:\> $Snapshots | ? { ((get-date) - (Get-Date $_.created)).days -ge 5 } | Remove-HPOVStorageVolumeSnapshot


</pre>
Get all of the available storage volume snapshots for 'Volume 1', then remove any snapshots as old or older than 5 days.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVStorageVolume | Get-HPOVStorageVolumeSnapshot | Remove-HPOVStorageVolumeSnapshot

</pre>
Remove all Storage Volume Snapshots managed by HPE OneView.

            
            

***
<div align=right><a href="#Top">Top</a></div>



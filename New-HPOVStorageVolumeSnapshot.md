<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

New-HPOVStorageVolumeSnapshot

#### SYNOPSIS

Create new Storage Volume Snapshot resource.

#### SYNTAX

<pre><code> New-HPOVStorageVolumeSnapshot [-Volume] &lt;Object&gt; [[-Name] &lt;String&gt;] [[-Description] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will help create a Storage Volume Snapshot from an existing Storage Volume resource.  If a Snapshot Storage Pool has not been configured for the Storage Volume, the Snapshot cannot be created.

#### PARAMETERS


`-Volume <Object>`

	Specify the Storage Volume object to create a snapshot for. 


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


`-Name [<String>]`

	Name of Snapshot.  The parameter defaults to '{volumeName}_{timestamp}' variables provided by the appliance. 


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
<td>1</td></tr>
<tr>
<td>Default value</td>
<td>{volumeName}_{timestamp} </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Description [<String>]`

	The description for the Storage Volume Snapshot. 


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
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>(${Global:ConnectedSessions} | ? Default) </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByPropertyName)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**HPOneView.Storage.Volume [System.Management.Automation.PSCustomObject]**_
 <p> <p>

#### OUTPUTS
_**HPOneView.Applinace.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async task to create storage volume snapshot.
 <p> _**System.Collections.ArrayList <HPOneView.Applinace.TaskResource>**_
 <p> Multiple async tasks
 <p>
#### RELATED LINKS

* [Get-HPOVStorageVolumeSnapshot] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageVolumeSnapshot) 
* [Remove-HPOVStorageVolumeSnapshot] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStorageVolumeSnapshot) 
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
        
PS C:\> Get-HPOVStorageVolume 'Volume 1' -ApplianceConnection hpov.domain.com | New-HPOVStorageVolumeSnapshot

</pre>
Create a new storage volume snapshot using the default values.

            
            

***
<div align=right><a href="#Top">Top</a></div>



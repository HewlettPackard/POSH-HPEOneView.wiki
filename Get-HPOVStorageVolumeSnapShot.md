<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVStorageVolumeSnapShot

#### SYNOPSIS

Retrieve Storage Volume Snapshot resource(s).

#### SYNTAX

<pre><code> Get-HPOVStorageVolumeSnapShot [-Volume] &lt;Object&gt; [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will display all of the avialable snapshots for a given Storage Volume or multiple Storage Volumes.

#### PARAMETERS


`-Volume <Object>`

	Aliases [-Name] 

  Specify the resource object or name of the Storage Volume to display existing snapshots for. 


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
 <p> Storage Volume resource.
 <p>

#### OUTPUTS
_**System.Collections.ArrayList <HPOneView.Storage.VolumeSnapshot>**_
 <p> Multiple storage volume snapshot resources
 <p> _**HPOneView.Storage.VolumeSnapshot [System.Management.Automation.PSCustomObject]**_
 <p> Formatted table view of storage volume snapshot resources
 <p>
#### RELATED LINKS

* [New-HPOVStorageVolumeSnapshot] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVStorageVolumeSnapshot) 
* [Remove-HPOVStorageVolumeSnapshot] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStorageVolumeSnapshot) 
* [ConvertTo-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/ConvertTo-HPOVStorageVolume) 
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
        
PS C:\> Get-HPOVStorageVolume | Get-HPOVStorageVolumeSnapShot
Appliance       Name                                       Parent Volume               State             Capacity
---------       ----                                       -------------               -----             --------
hpov.domain.com Vol1_20160211220746                        Vol1                        Configured (None) 10.00 GB
hpov.domain.com Vol1_20160224235647                        Vol1                        Configured (None) 10.00 GB
hpov.domain.com Vol1_20160224235716                        Vol1                        Configured (None) 10.00 GB
hpov.domain.com Shared 1_20160224232717                    Shared 1                    Configured (None) 1,000.00 GB
hpov.domain.com Shared 1_20160224235621                    Shared 1                    Configured (None) 1,000.00 GB
hpov.domain.com Shared 1 Snapshot Converted_20160225214317 Shared 1 Snapshot Converted Configured (None) 1,000.00 GB


</pre>
Return all storage volume snapshot resource objects from all available storage volume resources.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVStorageVolume 'Volume 1' | Get-HPOVStorageVolumeSnapShot

</pre>
Get available storage volume snapshots from a specific Storage Volume.

            
            

***
<div align=right><a href="#Top">Top</a></div>



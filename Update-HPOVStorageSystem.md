<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Update-HPOVStorageSystem

#### SYNOPSIS

Update/Refresh available Storage Systems

#### SYNTAX

<pre><code> Update-HPOVStorageSystem [[-StorageSystem] &lt;Object&gt;] [-ApplianceConnection] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will update or refresh all or a specific storage system configured on the HPE OneView appliance.  A specific Storage System can be searched for by using the System Name (not FQDN) or Serial Number.

#### PARAMETERS


`-StorageSystem [<Object>]`

	Aliases [-Name] 

 The Name or Resource Object of the specific Storage System to update/refresh. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ApplianceConnection <Object>`

	Aliases [-Appliance] 

  
 Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used. 
  
 Default Value: ${Global:ConnectedSessions} | ? Default 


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
<td>true (ByPropertyName)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**HPOneView.Storage.System [System.Management.Automation.PSCustomObject]**_
 <p> Single Storage System
 
 System.Array <HPOneView.Storage.System>
 Multiple Storage Systems
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async task resource to update Storage System.
 <p> _**System.Collections.ArrayList <HPOneView.Appliance.TaskResource>**_
 <p> Multiple Async task resources to udpate Storage Systems.
 <p>
#### RELATED LINKS

* [Get-HPOVStorageSystem] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageSystem) 
* [Add-HPOVStorageSystem] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVStorageSystem) 
* [Remove-HPOVStorageSystem] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStorageSystem) 
* [Get-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStoragePool) 
* [Add-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVStoragePool) 
* [Remove-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStoragePool) 
* [Get-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageVolumeTemplate) 
* [New-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVStorageVolumeTemplate) 
* [Remove-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStorageVolumeTemplate)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Update-HPOVStorageSystem -name HP3PAR_1

</pre>
Get all storage system resource objects managed by the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVStorageSystem | Update-HPOVStorageSystem

</pre>
Get all managed Storage Systems and refresh them.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Update-HPOVStorageSystem

#### SYNOPSIS

Update/Refresh available Storage Systems

#### SYNTAX

<pre><code> Update-HPOVStorageSystem [[-StorageSystem] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Update-HPOVStorageSystem [[-SerialNumber] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will update or refresh all or a specific storage system configured on the HP OneView appliance.  A specific Storage System can be searched for by using the System Name (not FQDN) or Serial Number.

#### PARAMETERS


`-StorageSystem [<Object>]`

	Aliases [-Name] 

 Optional. The Name, URI or Resource Object of the specific Storage System to update/refresh. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-SerialNumber [<String>]`

	Optional. The Serial Number of the specific Storage System to update/refresh. 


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
_**System.Management.Automation.PSCustomObject**_
 <p> Single Storage System
 
 System.Array
 Multiple Storage Systems
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Single Storage System
 <p> _**System.Array**_
 <p> Multiple Storage Systems
 <p>
#### RELATED LINKS

* [Get-HPOVStorageSystem] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageSystem) 
* [Add-HPOVStorageSystem] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVStorageSystem) 
* [Remove-HPOVStorageSystem] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStorageSystem) 
* [Get-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStoragePool) 
* [Add-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVStoragePool) 
* [Remove-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStoragePool) 
* [Get-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageVolumeTemplate) 
* [New-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVStorageVolumeTemplate) 
* [Remove-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStorageVolumeTemplate)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Update-HPOVStorageSystem -name HP3PAR_1

</pre>
Get all storage system resource objects managed by the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVStorageSystem | Update-HPOVStorageSystem

</pre>
Get all managed Storage Systems and refresh them.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Update-HPOVStorageSystem

#### SYNOPSIS

Update/Refresh available Storage Systems

#### SYNTAX

<pre><code> Update-HPOVStorageSystem [[-StorageSystem] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Update-HPOVStorageSystem [[-SerialNumber] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will update or refresh all or a specific storage system configured on the HP OneView appliance.  A specific Storage System can be searched for by using the System Name (not FQDN) or Serial Number.

#### PARAMETERS


`-StorageSystem [<Object>]`

	Aliases [-Name] 

 Optional. The Name, URI or Resource Object of the specific Storage System to update/refresh. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-SerialNumber [<String>]`

	Optional. The Serial Number of the specific Storage System to update/refresh. 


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
_**System.Management.Automation.PSCustomObject**_
 <p> Single Storage System
 
 System.Array
 Multiple Storage Systems
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Single Storage System
 <p> _**System.Array**_
 <p> Multiple Storage Systems
 <p>
#### RELATED LINKS

* [Get-HPOVStorageSystem] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageSystem) 
* [Add-HPOVStorageSystem] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVStorageSystem) 
* [Remove-HPOVStorageSystem] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStorageSystem) 
* [Get-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStoragePool) 
* [Add-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVStoragePool) 
* [Remove-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStoragePool) 
* [Get-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageVolumeTemplate) 
* [New-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVStorageVolumeTemplate) 
* [Remove-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStorageVolumeTemplate)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Update-HPOVStorageSystem -name HP3PAR_1

</pre>
Get all storage system resource objects managed by the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVStorageSystem | Update-HPOVStorageSystem

</pre>
Get all managed Storage Systems and refresh them.

            
            

***
<div align=right><a href="#Top">Top</a></div>



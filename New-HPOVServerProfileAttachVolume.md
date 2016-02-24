<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

New-HPOVServerProfileAttachVolume

#### SYNOPSIS

Create volume attachment object for a server profile.

#### SYNTAX

<pre><code> New-HPOVServerProfileAttachVolume [-VolumeID] &lt;Int32&gt; [-Volume] &lt;Object&gt; [[-LunIdType] &lt;String&gt;] [[-ProfileConnectionID] &lt;Int32&gt;] [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVServerProfileAttachVolume [-VolumeID] &lt;Int32&gt; [[-Volume] &lt;Object&gt;] [-Name] &lt;Object&gt; [-StoragePool] &lt;Object&gt; [[-StorageSystem] &lt;Object&gt;] [[-Capacity] &lt;Int64&gt;] [[-full] &lt;SwitchParameter&gt;] [[-permanent] &lt;SwitchParameter&gt;] [[-shared] &lt;SwitchParameter&gt;] [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [[-ProfileConnectionID] &lt;Int32&gt;] [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVServerProfileAttachVolume [-VolumeID] &lt;Int32&gt; [[-Volume] &lt;Object&gt;] [-Name] &lt;Object&gt; [-StoragePool] &lt;Object&gt; [[-StorageSystem] &lt;Object&gt;] [[-Capacity] &lt;Int64&gt;] [[-full] &lt;SwitchParameter&gt;] [[-permanent] &lt;SwitchParameter&gt;] [[-shared] &lt;SwitchParameter&gt;] [[-LunIdType] &lt;String&gt;] [[-ProfileConnectionID] &lt;Int32&gt;] [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVServerProfileAttachVolume [-VolumeID] &lt;Int32&gt; [-Volume] &lt;Object&gt; [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [[-ProfileConnectionID] &lt;Int32&gt;] [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

A helper CMDLET to assist with attaching Storage Volumes when creating (New-HPOVServerProfile) a server profile.  The returned resource will contain a volume storage PowerShell resource to attach to a Server Profile.

#### PARAMETERS


`-VolumeID [<Int32>]`

	Aliases [-id] 

 The numeric identifier for this volume.  Does not pertain to exported LUN ID value on array. 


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
<td>1 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Volume [<Object>]`

	The Volume Name, URI or Object to attach. 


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


`-Name <Object>`

	 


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
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-StoragePool <Object>`

	 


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


`-StorageSystem [<Object>]`

	 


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


`-Capacity [<Int64>]`

	 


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
<td>0 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-full [<SwitchParameter>]`

	 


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


`-permanent [<SwitchParameter>]`

	 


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


`-shared [<SwitchParameter>]`

	 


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


`-LunIdType [<String>]`

	Aliases [-type] 

  Specify Auto or Manual for the LUN ID assignment type.  If Manual, use the -LunID parameter and provide a numerical value. 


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
<td>Auto </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-LunID <Int32>`

	The Host LUN ID numerical value that will be configured in the Volume export on the Storage System.  Accepted range: 0-254 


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
<td>0 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ProfileConnectionID [<Int32>]`

	The Server Profile Connection ID.  If value is not provided, the New-HPOVServerProfile will attempt to detect the FC connection that will map to the Volume. 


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
<td>5</td></tr>
<tr>
<td>Default value</td>
<td>0 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ApplianceConnection [<Array>]`

	Aliases [-Appliance] 

  
 Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). 
  
 Default Value: ${Global:ConnectSessions} 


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
<td>${Global:ConnectedSessions} </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**System.String**_
 <p> Storage Volume Name or URI
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Storage Volume Resource object
 <p>

#### OUTPUTS
_**HPOneView.Profile.SanVolume [System.Management.Automation.PSCustomObject]**_
 <p> Returns a storage volume attachment object which may be used during profile creation.  Returned resource:
 
 Example 1. Auto Host LUN ID
 id                     : 0
 lunType                : Auto
 volumeUri              : /rest/storage-volumes/{guid}
 volumeStoragePoolUri   : /rest/storage-pools/{guid}
 volumeStorageSystemUri : /rest/storage-systems/{guid}
 storagePaths           : {}
 
 Example 2. Manual Host LUN ID
 id                     : 0
 lunType                : Manual
 volumeUri              : /rest/storage-volumes/{guid}
 volumeStoragePoolUri   : /rest/storage-pools/{guid}
 volumeStorageSystemUri : /rest/storage-systems/{guid}
 storagePaths           : {}
 lun                    : 10
 
 Example 3. 100GB Ephemeral Volume Auto Host LUN ID
 id                             : 0
 lunType                        : Auto
 volumeUri                      : null
 volumeStoragePoolUri           : /rest/storage-pools/{guid}
 volumeStorageSystemUri         : /rest/storage-systems/{guid}
 storagePaths                   : {}
 name                           : VolumeName1
 volumeProvisionedCapacityBytes : 107374182400
 volumeProvisionType            : Thin
 permanent                      : False
 volumeShareable                : False
 <p>
#### RELATED LINKS

* [New-HPOVServerProfile] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVServerProfile) 
* [Get-HPOVServerProfile] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVServerProfile) 
* [Get-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVStorageVolume)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $attachVolume = New-HPOVServerProfileAttachVolume -volumeid 1 -volume Volume1

</pre>
Create a Volume Attach object that maps to the 'Volume1' storage volume with an Auto assigned Host LUN ID.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $attachVolume = Get-HPOVStorageVolume Volume1 | New-HPOVServerProfileAttachVolume -volumeid 1

</pre>
Get the 'Volume1' Storage Volume via the Get-HPOVStorageVolume cmdlet, and pipe the resource object to the Get-HPOVServerProfileAttachVolume cmdlet.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $attachVolume = Get-HPOVStorageVolume Volume1 | New-HPOVServerProfileAttachVolume -volumeid 1 -lunidtype manual -lunid 1

</pre>
Get the 'Volume1' Storage Volume via the Get-HPOVStorageVolume cmdlet, and pipe the resource object to the Get-HPOVServerProfileAttachVolume cmdlet, providing a manual Host LUN ID.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> $attachVolume = New-HPOVStorageVolume Volume1 | Get-HPOVServerProfileAttachVolume -volumeid 1 -lunidtype manual -lunid 1 -evenpathdisabled

</pre>
Get the 'Volume1' Storage Volume via the Get-HPOVStorageVolume cmdlet, and pipe the resource object to the Get-HPOVServerProfileAttachVolume cmdlet, providing a manual Host LUN ID and disabling FC Even Path.
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> $volume1 = Get-HPOVStorageVolume Volume1 | New-HPOVServerProfileAttachVolume -volumeid 1
PS C:\> $volume2 = Get-HPOVStorageVolume SharedVolume1 | New-HPOVServerProfileAttachVolume -volumeid 2
PS C:\> $attachVolumes = @($volume1,$volume2)


</pre>
Get the 'Volume1' and 'SharedVolume1' Storage Volumes via the Get-HPOVStorageVolume cmdlet, and pipe the resource objects to the Get-HPOVServerProfileAttachVolume cmdlet, saving to $attachVolumes array.
 
<pre>-------------------------- EXAMPLE 6 --------------------------
        
PS C:\> $attachVolume1 = Get-HPOVStoragePool CPG_R5_1 | New-HPOVServerProfileAttachVolume -volumeid 1 -name "PrivateVol1" -capacity 100

</pre>


            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="top"></a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

New-HPOVProfileAttachVolume

#### SYNOPSIS

Create volume attachment for a server profile.

#### SYNTAX

<pre><code> New-HPOVProfileAttachVolume [[-VolumeID] &lt;Int32&gt;] [-Volume] &lt;Object&gt; [[-LunIdType] &lt;String&gt;] [[-ProfileConnectionID] &lt;Int32&gt;] [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVProfileAttachVolume [-ServerProfile] &lt;Object&gt; [[-VolumeID] &lt;Int32&gt;] [-Name] &lt;Object&gt; [-StoragePool] &lt;Object&gt; [[-StorageSystem] &lt;Object&gt;] [[-Capacity] &lt;Int64&gt;] [[-Full] &lt;SwitchParameter&gt;] [[-Permanent] &lt;SwitchParameter&gt;] [[-LunIdType] &lt;String&gt;] [[-LunID] &lt;Int32&gt;] [[-ProfileConnectionID] &lt;Int32&gt;] [[-HostOStype] &lt;String&gt;] [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVProfileAttachVolume [-ServerProfile] &lt;Object&gt; [[-VolumeID] &lt;Int32&gt;] [-Volume] &lt;Object&gt; [[-LunIdType] &lt;String&gt;] [[-LunID] &lt;Int32&gt;] [[-ProfileConnectionID] &lt;Int32&gt;] [[-HostOStype] &lt;String&gt;] [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVProfileAttachVolume [[-VolumeID] &lt;Int32&gt;] [-Name] &lt;Object&gt; [-StoragePool] &lt;Object&gt; [[-StorageSystem] &lt;Object&gt;] [[-Capacity] &lt;Int64&gt;] [[-Full] &lt;SwitchParameter&gt;] [[-Permanent] &lt;SwitchParameter&gt;] [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [[-ProfileConnectionID] &lt;Int32&gt;] [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVProfileAttachVolume [[-VolumeID] &lt;Int32&gt;] [-Name] &lt;Object&gt; [-StoragePool] &lt;Object&gt; [[-StorageSystem] &lt;Object&gt;] [[-Capacity] &lt;Int64&gt;] [[-Full] &lt;SwitchParameter&gt;] [[-Permanent] &lt;SwitchParameter&gt;] [[-LunIdType] &lt;String&gt;] [[-ProfileConnectionID] &lt;Int32&gt;] [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVProfileAttachVolume [[-VolumeID] &lt;Int32&gt;] [-Volume] &lt;Object&gt; [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [[-ProfileConnectionID] &lt;Int32&gt;] [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will assist with creating a Storage Volume object to then attach to a new Server Profile being created (New-HPOVServerProfile), and attach either an existing Storage Volume (Get-HPOVStorageVolume) or new Ephemeral Volume to an existing Server Profile (Get-HPOVServerProfile).  If attempting to attach to an existing Server Profile, the HostOSType parameter is required, and will enable SAN Management within the Server Profile, if the Server Hardware resource supports the feature.

#### PARAMETERS


`-ServerProfile <Object>`

	An existing Server Profile resource object from Get-HPOVServerProfile Cmdlet. 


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
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>1 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Volume <Object>`

	The Volume Name, URI or Object to attach. 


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


`-Name <Object>`

	Ephemeral Storage Volume resource name. 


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

	The Storage Resource Pool object to provision the Ephemeral Volume from. 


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


`-StorageSystem [<Object>]`

	If provided a StoragePool Resource Name, you must provide the StorageSystem name value if there are multiple Storage Pool resources with the same name. 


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

	The requested Ephemeral Volume storage capacity in GB.  e.g. 20 to specify 20GB. 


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
<td>10240 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Full [<SwitchParameter>]`

	Specify if the Ephemeral Volume provisioning type should be Thick. Default is Thin Volume. 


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


`-Permanent [<SwitchParameter>]`

	Specify if the Ephemeral Volume should be permanent. 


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


`-LunID [<Int32>]`

	The Host LUN ID numerical value that will be configured in the Volume export on the Storage System.  Accepted range: 0-254 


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


`-HostOStype [<String>]`

	Aliases [-OS] 

  
 Specify the Host OS type, which will set the Host OS value when HP OneView creates the Host object on the Storage System.  This parameter is only necessary if the Server Profile object does not have SAN Management enabled. 
 	 
 Accepted values: 
  
 * CitrixXen = "Citrix Xen Server 5.x/6.x" 
 * AIX   = "AIX" 
 * IBMVIO= "IBM VIO Server" 
 * RHEL4 = "RHE Linux (Pre RHEL 5)" 
 * RHEL3 = "RHE Linux (Pre RHEL 5)" 
 * RHEL  = "RHE Linux (5.x, 6.x)" 
 * RHEV  = "RHE Virtualization (5.x, 6.x)" 
 * VMware= "ESX 4.x/5.x" 
 * Win2k3= "Windows 2003" 
 * Win2k8= "Windows 2008/2008 R2" 
 * Win2k12   = "Windows 2012 / WS2012 R2" 
 * OpenVMS   = "OpenVMS" 
 * Egenera   = "Egenera" 
 * Exanet= "Exanet" 
 * Solaris9  = "Solaris 9/10" 
 * Solaris10 = "Solaris 9/10" 
 * Solaris11 = "Solaris 11" 
 * ONTAP = "NetApp/ONTAP" 
 * OEL   = "OE Linux UEK (5.x, 6.x)" 
 * HPUX11iv1 = "HP-UX (11i v1, 11i v2)" 
 * HPUX11iv2 = "HP-UX (11i v1, 11i v2)" 
 * HPUX11iv3 = "HP-UX (11i v3)" 
 * SUSE  = "SuSE (10.x, 11.x)" 
 * SUSE9 = "SuSE Linux (Pre SLES 10)" 
 * Inform= "InForm" 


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


`-ApplianceConnection [<Array>]`

	 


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
<td>true (ByPropertyName)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**System.String**_
 <p> Storage Volume Name or URI
 <p> _**HPOneView.Storage.Volume [System.Management.Automation.PSCustomObject]**_
 <p> Storage Volume Resource object
 <p>

#### OUTPUTS
_**HPONeView.Appliance.AsyncTask [System.Management.Automation.PSCustomObject]**_
 <p> When attaching a one or more Storage Volumes to an existing Server Profile, an Appliance Async Task will be created.
 <p> _**HPOneView.Profile.SanVolume [System.Management.Automation.PSCustomObject]**_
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

* [New-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVProfile) 
* [Get-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVProfile) 
* [Get-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageVolume)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $attachVolume = New-HPOVProfileAttachVolume -volumeid 1 -volume Volume1

</pre>
Create a Volume Attach object that maps to the 'Volume1' storage volume with an Auto assigned Host LUN ID.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $attachVolume = Get-HPOVStorageVolume Volume1 | New-HPOVProfileAttachVolume -volumeid 1

</pre>
Get the 'Volume1' Storage Volume via the Get-HPOVStorageVolume Cmdlet, and pipe the resource object to the Get-HPOVServerProfileAttachVolume Cmdlet.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $attachVolume = Get-HPOVStorageVolume Volume1 | New-HPOVProfileAttachVolume -volumeid 1 -lunidtype manual -lunid 1

</pre>
Get the 'Volume1' Storage Volume via the Get-HPOVStorageVolume Cmdlet, and pipe the resource object to the Get-HPOVServerProfileAttachVolume Cmdlet, providing a manual Host LUN ID.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> $attachVolume = New-HPOVStorageVolume Volume1 | Get-HPOVProfileAttachVolume -volumeid 1 -lunidtype manual -lunid 1 -evenpathdisabled

</pre>
Get the 'Volume1' Storage Volume via the Get-HPOVStorageVolume Cmdlet, and pipe the resource object to the Get-HPOVServerProfileAttachVolume Cmdlet, providing a manual Host LUN ID and disabling FC Even Path.
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> $volume1 = Get-HPOVStorageVolume Volume1 | New-HPOVProfileAttachVolume -volumeid 1
PS C:\> $volume2 = Get-HPOVStorageVolume SharedVolume1 | New-HPOVProfileAttachVolume -volumeid 2
PS C:\> $attachVolumes = @($volume1,$volume2)


</pre>
Get the 'Volume1' and 'SharedVolume1' Storage Volumes via the Get-HPOVStorageVolume Cmdlet, and pipe the resource objects to the Get-HPOVServerProfileAttachVolume Cmdlet, saving to $attachVolumes array.
 
<pre>-------------------------- EXAMPLE 6 --------------------------
        
PS C:\> $storagepool = Get-HPOVStoragePool HPNetworking_R1_FC
PS C:\> $sp = Get-HPOVProfile 'chef-web01'
PS C:\> New-HPOVProfileAttachVolume -ServerProfile $sp -Name 'Chef Web01 Vol 2' -StoragePool $storagepool | Wait-HPOVTaskComplete


</pre>
Attach a new 10Gb Ephemeral Volume to an existing Server Profile.
 
<pre>-------------------------- EXAMPLE 7 --------------------------
        
PS C:\> $sp = Get-HPOVProfile 'chef-web01'

</pre>
PS C:\> Get-HPOVStorageVolume 'My New Volume 3' | New-HPOVProfileAttachVolume -ServerProfile $sp | Wait-HPOVTaskComplete

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Wait-HPOVTaskStart

#### SYNOPSIS

Wait for a task to start.

#### SYNTAX

<pre><code> Wait-HPOVTaskStart [-task] &lt;Object&gt; [[-timeout] &lt;TimeSpan&gt;]  [&lt;CommonParameters&gt;]</code></pre>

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
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Task completion or error message.
 <p>
#### RELATED LINKS

* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete) 
* [Get-HPOVTask] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVTask)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Wait-HPOVTaskstart /rest/tasks/F08EE040-DBA7-4806-BB62-993DD0CB4250

</pre>
Wait for task to start

            
            

***
<div align=right><a href="#Top">Top</a></div>



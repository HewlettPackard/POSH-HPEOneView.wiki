<a name="top"></a>
 <h4><a href="#4.10">Library Version 4.10</a></h4>
 <h4><a href="#4.00">Library Version 4.00</a></h4>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <a name="4.10"></a>

### <u>HPE OneView 4.10 Library</u>

## New-HPOVServerProfileAttachVolume
<p>
Create volume attachment for a server profile.

### SYNTAX
<p>
<pre><code>New-HPOVServerProfileAttachVolume [-Volume] &lt;Array&gt; [-VolumeID] &lt;Int32&gt; [-LunIdType] &lt;String&gt;[ [-BootVolume] &lt;SwitchParameter&gt;][ [-TargetPortAssignment] &lt;SwitchParameter&gt;][ [-TargetAddresses] &lt;Array&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume [-Name] &lt;Object&gt;[ [-VolumeTemplate] &lt;Object&gt;] [-ServerProfile] &lt;Object&gt;[ [-PassThru] &lt;SwitchParameter&gt;] [-VolumeID] &lt;Int32&gt; [-Capacity] &lt;Int64&gt;[ [-ProvisioningType] &lt;String&gt;][ [-Full] &lt;SwitchParameter&gt;][ [-Permanent] &lt;SwitchParameter&gt;][ [-DataProtectionLevel] &lt;String&gt;][ [-EnableAdaptiveOptimization] &lt;Bool&gt;] [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [-HostOStype] &lt;String&gt;[ [-BootVolume] &lt;SwitchParameter&gt;][ [-TargetPortAssignment] &lt;SwitchParameter&gt;][ [-TargetAddresses] &lt;Array&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume [-ServerProfile] &lt;Object&gt; [-Name] &lt;Object&gt; [-StoragePool] &lt;Object&gt;[ [-PassThru] &lt;SwitchParameter&gt;] [-VolumeID] &lt;Int32&gt; [-StorageSystem] &lt;Object&gt; [-Capacity] &lt;Int64&gt;[ [-ProvisioningType] &lt;String&gt;][ [-Full] &lt;SwitchParameter&gt;][ [-Permanent] &lt;SwitchParameter&gt;][ [-DataProtectionLevel] &lt;String&gt;][ [-EnableAdaptiveOptimization] &lt;Bool&gt;] [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [-HostOStype] &lt;String&gt;[ [-BootVolume] &lt;SwitchParameter&gt;][ [-TargetPortAssignment] &lt;SwitchParameter&gt;][ [-TargetAddresses] &lt;Array&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume [-ServerProfile] &lt;Object&gt; [-Volume] &lt;Array&gt;[ [-PassThru] &lt;SwitchParameter&gt;] [-VolumeID] &lt;Int32&gt; [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [-HostOStype] &lt;String&gt;[ [-BootVolume] &lt;SwitchParameter&gt;][ [-TargetPortAssignment] &lt;SwitchParameter&gt;][ [-TargetAddresses] &lt;Array&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume [-Name] &lt;Object&gt; [-StoragePool] &lt;Object&gt; [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [-VolumeID] &lt;Int32&gt; [-StorageSystem] &lt;Object&gt; [-Capacity] &lt;Int64&gt;[ [-ProvisioningType] &lt;String&gt;][ [-Full] &lt;SwitchParameter&gt;][ [-Permanent] &lt;SwitchParameter&gt;][ [-DataProtectionLevel] &lt;String&gt;][ [-EnableAdaptiveOptimization] &lt;Bool&gt;][ [-BootVolume] &lt;SwitchParameter&gt;][ [-TargetPortAssignment] &lt;SwitchParameter&gt;][ [-TargetAddresses] &lt;Array&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume [-Name] &lt;Object&gt; [-StoragePool] &lt;Object&gt; [-VolumeID] &lt;Int32&gt; [-StorageSystem] &lt;Object&gt; [-Capacity] &lt;Int64&gt;[ [-ProvisioningType] &lt;String&gt;][ [-Full] &lt;SwitchParameter&gt;][ [-Permanent] &lt;SwitchParameter&gt;][ [-DataProtectionLevel] &lt;String&gt;][ [-EnableAdaptiveOptimization] &lt;Bool&gt;] [-LunIdType] &lt;String&gt;[ [-BootVolume] &lt;SwitchParameter&gt;][ [-TargetPortAssignment] &lt;SwitchParameter&gt;][ [-TargetAddresses] &lt;Array&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume [-Volume] &lt;Array&gt; [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [-VolumeID] &lt;Int32&gt;[ [-BootVolume] &lt;SwitchParameter&gt;][ [-TargetPortAssignment] &lt;SwitchParameter&gt;][ [-TargetAddresses] &lt;Array&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume[ [-Permanent] &lt;SwitchParameter&gt;][ [-EnableAdaptiveOptimization] &lt;Bool&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume[ [-Permanent] &lt;SwitchParameter&gt;][ [-EnableAdaptiveOptimization] &lt;Bool&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This Cmdlet will assist with creating a Storage Volume object to then attach to a new Server Profile being created (New-HPOVServerProfile), and attach either an existing Storage Volume (Get-HPOVStorageVolume) or new Ephemeral Volume to an existing Server Profile (Get-HPOVServerProfile).  If attempting to attach to an existing Server Profile, the HostOSType parameter is required, and will enable SAN Management within the Server Profile, if the Server Hardware resource supports the feature.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -BootVolume &lt;SwitchParameter&gt;<p>
Aliases [-Bootable]

Use to indicate this volume is a bootable device.  When using this parameter, the Server Profile"s FC Connection(s) BootVolumeSource parameter set to "ManagedVolume".  
	
This parameter is only applicable with Private volumes.

<table><tbody><tr><td>Aliases</td><td>Bootable</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Capacity &lt;Int64&gt;<p>
The requested Ephemeral Volume storage capacity in GB.  e.g. 20 to specify 20GB.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -DataProtectionLevel &lt;String&gt;<p>
Specify the StoreVirtual protection level (aka Network RAID) for the volume.  Allowed values are:

	* NetworkRaid0None
	* NetworkRaid5SingleParity
	* NetworkRaid10Mirror2Way
	* NetworkRaid10Mirror3Way
	* NetworkRaid10Mirror4Way
	* NetworkRaid6DualParity


<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -EnableAdaptiveOptimization &lt;Bool&gt;<p>
Specify if HPE StoreVirtual volume Adaptive Optimization is enabled.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Full &lt;SwitchParameter&gt;<p>
DEPRECATED.  This parameter is replaced by ProvisioningType.

Specify if the Ephemeral Volume provisioning type should be Thick. Default is Thin Volume.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -HostOStype &lt;String&gt;<p>
Aliases [-OS]

Specify the Host OS type, which will set the Host OS value when HPE OneView creates the Host object on the Storage System.  This parameter is only necessary if the Server Profile object does not have SAN Management enabled.
	
Accepted values:

	* CitrixXen = "Citrix Xen Server 5.x/6.x"
	* AIX       = "AIX"
	* IBMVIO    = "IBM VIO Server"
	* RHEL4     = "RHE Linux (Pre RHEL 5)"
	* RHEL3     = "RHE Linux (Pre RHEL 5)"
	* RHEL      = "RHE Linux (5.x, 6.x)"
	* RHEV      = "RHE Virtualization (5.x, 6.x)"
	* VMware    = "ESX 4.x/5.x"
	* Win2k3    = "Windows 2003"
	* Win2k8    = "Windows 2008/2008 R2"
	* Win2k12   = "Windows 2012 / WS2012 R2"
	* OpenVMS   = "OpenVMS"
	* Egenera   = "Egenera"
	* Exanet    = "Exanet"
	* Solaris9  = "Solaris 9/10"
	* Solaris10 = "Solaris 9/10"
	* Solaris11 = "Solaris 11"
	* ONTAP     = "NetApp/ONTAP"
	* OEL       = "OE Linux UEK (5.x, 6.x)"
	* HPUX11iv1 = "HPE-UX (11i v1, 11i v2)"
	* HPUX11iv2 = "HPE-UX (11i v1, 11i v2)"
	* HPUX11iv3 = "HPE-UX (11i v3)"
	* SUSE      = "SuSE (10.x, 11.x)"
	* SUSE9     = "SuSE Linux (Pre SLES 10)"
	* Inform    = "InForm"

<table><tbody><tr><td>Aliases</td><td>OS</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -LunID &lt;Int32&gt;<p>
The Host LUN ID numerical value that will be configured in the Volume export on the Storage System.  Accepted range: 0-254

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -LunIdType &lt;String&gt;<p>
Aliases [-type]
 Specify Auto or Manual for the LUN ID assignment type.  If Manual, use the -LunID parameter and provide a numerical value.

<table><tbody><tr><td>Aliases</td><td>type</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>Auto</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;Object&gt;<p>
Ephemeral Storage Volume resource name.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -PassThru &lt;SwitchParameter&gt;<p>
Use this parameter to return the modified Server Profile object.  In order to save the changes, please use the Save-HPOVServerProfile Cmdlet.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Permanent &lt;SwitchParameter&gt;<p>
Specify if the Ephemeral Volume should be permanent.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ProvisioningType &lt;String&gt;<p>
Specify the volume provisioning type. Supported values:

	* Thin
	* Full
	* ThinDeduplication (only supported with HPE StoreServe)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>Thin</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ServerProfile &lt;Object&gt;<p>
An existing Server Profile resource object from Get-HPOVServerProfile Cmdlet.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -StoragePool &lt;Object&gt;<p>
The Storage Resource Pool object to provision the Ephemeral Volume from.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -StorageSystem &lt;Object&gt;<p>
If provided a StoragePool Resource Name, you must provide the StorageSystem name value if there are multiple Storage Pool resources with the same name.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -TargetAddresses &lt;Array&gt;<p>
An array of target Port ID(s) or WWN(s).  Example:  @("1:0:1", "1:2:1", "3:1:1", "4:0:0")

<table><tbody><tr><td>Aliases</td><td>wwpns</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -TargetPortAssignment &lt;SwitchParameter&gt;<p>
Define whether host initiator port(s) should be mapped to target storage ports automatically or manually.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Volume &lt;Array&gt;<p>
The Volume Name, URI or Object to attach.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VolumeID &lt;Int32&gt;<p>
Aliases [-id]
The numeric identifier for this volume.  Does not pertain to exported LUN ID value on array.

<table><tbody><tr><td>Aliases</td><td>id</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>1</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VolumeTemplate &lt;Object&gt;<p>
For Ephemeral (private) volumes that should be provisioned from Storage Volume Templates.  Provide a valid resource from Get-HPOVStorageVolumeTemplate.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.String**_

 Storage Volume Name or URI

 _**HPOneView.Storage.Volume [System.Management.Automation.PSCustomObject]**_

 Storage Volume Resource object



### Return Values

_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_

 

When attaching a one or more Storage Volumes to an existing Server Profile, an Appliance Async Task will be created

 _**HPOneView.Profile.SanVolume [System.Management.Automation.PSCustomObject]**_

 

Returns a storage volume attachment object which may be used during profile creation.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
$attachVolume = New-HPOVServerProfileAttachVolume -volumeid 1 -volume Volume1
</pre>
Create a Volume Attach object that maps to the "Volume1" storage volume with an Auto assigned Host LUN ID.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
$attachVolume = Get-HPOVStorageVolume Volume1 | New-HPOVServerProfileAttachVolume -volumeid 1
</pre>
Get the "Volume1" Storage Volume via the Get-HPOVStorageVolume Cmdlet, and pipe the resource object to the Get-HPOVServerProfileAttachVolume Cmdlet.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
$attachVolume = Get-HPOVStorageVolume Volume1 | New-HPOVServerProfileAttachVolume -volumeid 1 -lunidtype manual -lunid 1
</pre>
Get the "Volume1" Storage Volume via the Get-HPOVStorageVolume Cmdlet, and pipe the resource object to the Get-HPOVServerProfileAttachVolume Cmdlet, providing a manual Host LUN ID.


 <pre> -------------------------- EXAMPLE 4 --------------------------<p>
$volume1 = Get-HPOVStorageVolume Volume1 | New-HPOVServerProfileAttachVolume -volumeid 1
$volume2 = Get-HPOVStorageVolume SharedVolume1 | New-HPOVServerProfileAttachVolume -volumeid 2
$attachVolumes = @($volume1,$volume2)

</pre>
Get the "Volume1" and "SharedVolume1" Storage Volumes via the Get-HPOVStorageVolume Cmdlet, and pipe the resource objects to the Get-HPOVServerProfileAttachVolume Cmdlet, saving to $attachVolumes array.


 <pre> -------------------------- EXAMPLE 5 --------------------------<p>
$storagepool = Get-HPOVStoragePool R1_FC
$sp = Get-HPOVServerProfile "chef-web01"
New-HPOVServerProfileAttachVolume -ServerProfile $sp -Name "Chef Web01 Vol 2" -StoragePool $storagepool  | Wait-HPOVTaskComplete

</pre>
Attach a new 10Gb Ephemeral Volume to an existing Server Profile.


 <pre> -------------------------- EXAMPLE 6 --------------------------<p>
$sp = Get-HPOVServerProfile "chef-web01"
Get-HPOVStorageVolume "My New Volume 3" | New-HPOVServerProfileAttachVolume -ServerProfile $sp  | Wait-HPOVTaskComplete

</pre>
Attach an existing Storage Volume to a Server Profile.


 <pre> -------------------------- EXAMPLE 7 --------------------------<p>
$storagepool = Get-HPOVStoragePool R1_FC
$sp = Get-HPOVServerProfile "My Server Profile"
New-HPOVServerProfileAttachVolume -Name "My Server Profile Boot Vol" -ServerProfile $sp -StoragePool $storagepool -Bootable  | Wait-HPOVTaskComplete

</pre>
Add a bootable volume to an existing Server Profile.


 <pre> -------------------------- EXAMPLE 8 --------------------------<p>
$SVT = Get-HPOVStorageVolumeTemplate -Name StoreServe4-TPDD-SVT -ErrorAction Stop
$StorageVolumeObject = New-HPOVServerProfileAttachVolume -Name "Template 3 Private Vol 1" -VolumeTemplate $SVT
</pre>
Create a new ephemeral storage volume attachment, using a storage volume template.



### Related Links

* [New-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfile)
* [New-HPOVServerProfileAssign](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfileAssign)
* [New-HPOVServerProfileConnection](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfileConnection)
* [New-HPOVServerProfileLogicalDisk](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfileLogicalDisk)
* [New-HPOVServerProfileLogicalDiskController](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfileLogicalDiskController)
* [New-HPOVServerProfileTemplate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfileTemplate)
* [Remove-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVServerProfile)
* [Remove-HPOVServerProfileTemplate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVServerProfileTemplate)
* [Add-HPOVHypervisorManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVHypervisorManager)
* [Get-HPOVHypervisorManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVHypervisorManager)
* [Remove-HPOVHypervisorManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVHypervisorManager)
* [Set-HPOVHypervisorManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVHypervisorManager)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="4.00"></a>

### <u>HPE OneView 4.00 Library</u>

## New-HPOVServerProfileAttachVolume
<p>
Create volume attachment for a server profile.

### SYNTAX
<p>
<pre><code>New-HPOVServerProfileAttachVolume [-Volume] &lt;Array&gt; [-VolumeID] &lt;Int32&gt; [-LunIdType] &lt;String&gt;[ [-BootVolume] &lt;SwitchParameter&gt;][ [-TargetPortAssignment] &lt;SwitchParameter&gt;][ [-TargetAddresses] &lt;Array&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume [-Name] &lt;Object&gt;[ [-VolumeTemplate] &lt;Object&gt;] [-ServerProfile] &lt;Object&gt;[ [-PassThru] &lt;SwitchParameter&gt;] [-VolumeID] &lt;Int32&gt; [-Capacity] &lt;Int64&gt;[ [-ProvisioningType] &lt;String&gt;][ [-Full] &lt;SwitchParameter&gt;][ [-Permanent] &lt;SwitchParameter&gt;][ [-DataProtectionLevel] &lt;String&gt;][ [-EnableAdaptiveOptimization] &lt;Bool&gt;] [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [-HostOStype] &lt;String&gt;[ [-BootVolume] &lt;SwitchParameter&gt;][ [-TargetPortAssignment] &lt;SwitchParameter&gt;][ [-TargetAddresses] &lt;Array&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume [-ServerProfile] &lt;Object&gt; [-Name] &lt;Object&gt; [-StoragePool] &lt;Object&gt;[ [-PassThru] &lt;SwitchParameter&gt;] [-VolumeID] &lt;Int32&gt; [-StorageSystem] &lt;Object&gt; [-Capacity] &lt;Int64&gt;[ [-ProvisioningType] &lt;String&gt;][ [-Full] &lt;SwitchParameter&gt;][ [-Permanent] &lt;SwitchParameter&gt;][ [-DataProtectionLevel] &lt;String&gt;][ [-EnableAdaptiveOptimization] &lt;Bool&gt;] [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [-HostOStype] &lt;String&gt;[ [-BootVolume] &lt;SwitchParameter&gt;][ [-TargetPortAssignment] &lt;SwitchParameter&gt;][ [-TargetAddresses] &lt;Array&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume [-ServerProfile] &lt;Object&gt; [-Volume] &lt;Array&gt;[ [-PassThru] &lt;SwitchParameter&gt;] [-VolumeID] &lt;Int32&gt; [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [-HostOStype] &lt;String&gt;[ [-BootVolume] &lt;SwitchParameter&gt;][ [-TargetPortAssignment] &lt;SwitchParameter&gt;][ [-TargetAddresses] &lt;Array&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume [-Name] &lt;Object&gt; [-StoragePool] &lt;Object&gt; [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [-VolumeID] &lt;Int32&gt; [-StorageSystem] &lt;Object&gt; [-Capacity] &lt;Int64&gt;[ [-ProvisioningType] &lt;String&gt;][ [-Full] &lt;SwitchParameter&gt;][ [-Permanent] &lt;SwitchParameter&gt;][ [-DataProtectionLevel] &lt;String&gt;][ [-EnableAdaptiveOptimization] &lt;Bool&gt;][ [-BootVolume] &lt;SwitchParameter&gt;][ [-TargetPortAssignment] &lt;SwitchParameter&gt;][ [-TargetAddresses] &lt;Array&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume [-Name] &lt;Object&gt; [-StoragePool] &lt;Object&gt; [-VolumeID] &lt;Int32&gt; [-StorageSystem] &lt;Object&gt; [-Capacity] &lt;Int64&gt;[ [-ProvisioningType] &lt;String&gt;][ [-Full] &lt;SwitchParameter&gt;][ [-Permanent] &lt;SwitchParameter&gt;][ [-DataProtectionLevel] &lt;String&gt;][ [-EnableAdaptiveOptimization] &lt;Bool&gt;] [-LunIdType] &lt;String&gt;[ [-BootVolume] &lt;SwitchParameter&gt;][ [-TargetPortAssignment] &lt;SwitchParameter&gt;][ [-TargetAddresses] &lt;Array&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume [-Volume] &lt;Array&gt; [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [-VolumeID] &lt;Int32&gt;[ [-BootVolume] &lt;SwitchParameter&gt;][ [-TargetPortAssignment] &lt;SwitchParameter&gt;][ [-TargetAddresses] &lt;Array&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume[ [-Permanent] &lt;SwitchParameter&gt;][ [-EnableAdaptiveOptimization] &lt;Bool&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume[ [-Permanent] &lt;SwitchParameter&gt;][ [-EnableAdaptiveOptimization] &lt;Bool&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This Cmdlet will assist with creating a Storage Volume object to then attach to a new Server Profile being created (New-HPOVServerProfile), and attach either an existing Storage Volume (Get-HPOVStorageVolume) or new Ephemeral Volume to an existing Server Profile (Get-HPOVServerProfile).  If attempting to attach to an existing Server Profile, the HostOSType parameter is required, and will enable SAN Management within the Server Profile, if the Server Hardware resource supports the feature.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -BootVolume &lt;SwitchParameter&gt;<p>
Aliases [-Bootable]

Use to indicate this volume is a bootable device.  When using this parameter, the Server Profile's FC Connection(s) BootVolumeSource parameter set to 'ManagedVolume'.  
	
This parameter is only applicable with Private volumes.

<table><tbody><tr><td>Aliases</td><td>Bootable</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Capacity &lt;Int64&gt;<p>
The requested Ephemeral Volume storage capacity in GB.  e.g. 20 to specify 20GB.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -DataProtectionLevel &lt;String&gt;<p>
Specify the StoreVirtual protection level (aka Network RAID) for the volume.  Allowed values are:

	* NetworkRaid0None
	* NetworkRaid5SingleParity
	* NetworkRaid10Mirror2Way
	* NetworkRaid10Mirror3Way
	* NetworkRaid10Mirror4Way
	* NetworkRaid6DualParity


<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -EnableAdaptiveOptimization &lt;Bool&gt;<p>
Specify if HPE StoreVirtual volume Adaptive Optimization is enabled.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Full &lt;SwitchParameter&gt;<p>
DEPRECATED.  This parameter is replaced by ProvisioningType.

Specify if the Ephemeral Volume provisioning type should be Thick. Default is Thin Volume.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -HostOStype &lt;String&gt;<p>
Aliases [-OS]

Specify the Host OS type, which will set the Host OS value when HP OneView creates the Host object on the Storage System.  This parameter is only necessary if the Server Profile object does not have SAN Management enabled.
	
Accepted values:

	* CitrixXen = "Citrix Xen Server 5.x/6.x"
	* AIX       = "AIX"
	* IBMVIO    = "IBM VIO Server"
	* RHEL4     = "RHE Linux (Pre RHEL 5)"
	* RHEL3     = "RHE Linux (Pre RHEL 5)"
	* RHEL      = "RHE Linux (5.x, 6.x)"
	* RHEV      = "RHE Virtualization (5.x, 6.x)"
	* VMware    = "ESX 4.x/5.x"
	* Win2k3    = "Windows 2003"
	* Win2k8    = "Windows 2008/2008 R2"
	* Win2k12   = "Windows 2012 / WS2012 R2"
	* OpenVMS   = "OpenVMS"
	* Egenera   = "Egenera"
	* Exanet    = "Exanet"
	* Solaris9  = "Solaris 9/10"
	* Solaris10 = "Solaris 9/10"
	* Solaris11 = "Solaris 11"
	* ONTAP     = "NetApp/ONTAP"
	* OEL       = "OE Linux UEK (5.x, 6.x)"
	* HPUX11iv1 = "HP-UX (11i v1, 11i v2)"
	* HPUX11iv2 = "HP-UX (11i v1, 11i v2)"
	* HPUX11iv3 = "HP-UX (11i v3)"
	* SUSE      = "SuSE (10.x, 11.x)"
	* SUSE9     = "SuSE Linux (Pre SLES 10)"
	* Inform    = "InForm"

<table><tbody><tr><td>Aliases</td><td>OS</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -LunID &lt;Int32&gt;<p>
The Host LUN ID numerical value that will be configured in the Volume export on the Storage System.  Accepted range: 0-254

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -LunIdType &lt;String&gt;<p>
Aliases [-type]
 Specify Auto or Manual for the LUN ID assignment type.  If Manual, use the -LunID parameter and provide a numerical value.

<table><tbody><tr><td>Aliases</td><td>type</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>Auto</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;Object&gt;<p>
Ephemeral Storage Volume resource name.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -PassThru &lt;SwitchParameter&gt;<p>
Use this parameter to return the modified Server Profile object.  In order to save the changes, please use the Save-HPOVServerProfile Cmdlet.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Permanent &lt;SwitchParameter&gt;<p>
Specify if the Ephemeral Volume should be permanent.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ProvisioningType &lt;String&gt;<p>
Specify the volume provisioning type. Supported values:

	* Thin
	* Full
	* ThinDeduplication (only supported with HPE StoreServe)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>Thin</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ServerProfile &lt;Object&gt;<p>
An existing Server Profile resource object from Get-HPOVServerProfile Cmdlet.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -StoragePool &lt;Object&gt;<p>
The Storage Resource Pool object to provision the Ephemeral Volume from.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -StorageSystem &lt;Object&gt;<p>
If provided a StoragePool Resource Name, you must provide the StorageSystem name value if there are multiple Storage Pool resources with the same name.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -TargetAddresses &lt;Array&gt;<p>
An array of target Port ID(s) or WWN(s).  Example:  @('1:0:1', '1:2:1', '3:1:1', '4:0:0')

<table><tbody><tr><td>Aliases</td><td>wwpns</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -TargetPortAssignment &lt;SwitchParameter&gt;<p>
Define whether host initiator port(s) should be mapped to target storage ports automatically or manually.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Volume &lt;Array&gt;<p>
The Volume Name, URI or Object to attach.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VolumeID &lt;Int32&gt;<p>
Aliases [-id]
The numeric identifier for this volume.  Does not pertain to exported LUN ID value on array.

<table><tbody><tr><td>Aliases</td><td>id</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>1</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VolumeTemplate &lt;Object&gt;<p>
For Ephemeral (private) volumes that should be provisioned from Storage Volume Templates.  Provide a valid resource from Get-HPOVStorageVolumeTemplate.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.String**_

 Storage Volume Name or URI

 _**HPOneView.Storage.Volume [System.Management.Automation.PSCustomObject]**_

 Storage Volume Resource object



### Return Values

_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_

 

When attaching a one or more Storage Volumes to an existing Server Profile, an Appliance Async Task will be created

 _**HPOneView.Profile.SanVolume [System.Management.Automation.PSCustomObject]**_

 

Returns a storage volume attachment object which may be used during profile creation.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
$attachVolume = New-HPOVServerProfileAttachVolume -volumeid 1 -volume Volume1
</pre>
Create a Volume Attach object that maps to the 'Volume1' storage volume with an Auto assigned Host LUN ID.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
$attachVolume = Get-HPOVStorageVolume Volume1 | New-HPOVServerProfileAttachVolume -volumeid 1
</pre>
Get the 'Volume1' Storage Volume via the Get-HPOVStorageVolume Cmdlet, and pipe the resource object to the Get-HPOVServerProfileAttachVolume Cmdlet.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
$attachVolume = Get-HPOVStorageVolume Volume1 | New-HPOVServerProfileAttachVolume -volumeid 1 -lunidtype manual -lunid 1
</pre>
Get the 'Volume1' Storage Volume via the Get-HPOVStorageVolume Cmdlet, and pipe the resource object to the Get-HPOVServerProfileAttachVolume Cmdlet, providing a manual Host LUN ID.


 <pre> -------------------------- EXAMPLE 4 --------------------------<p>
$volume1 = Get-HPOVStorageVolume Volume1 | New-HPOVServerProfileAttachVolume -volumeid 1
$volume2 = Get-HPOVStorageVolume SharedVolume1 | New-HPOVServerProfileAttachVolume -volumeid 2
$attachVolumes = @($volume1,$volume2)

</pre>
Get the 'Volume1' and 'SharedVolume1' Storage Volumes via the Get-HPOVStorageVolume Cmdlet, and pipe the resource objects to the Get-HPOVServerProfileAttachVolume Cmdlet, saving to $attachVolumes array.


 <pre> -------------------------- EXAMPLE 5 --------------------------<p>
$storagepool = Get-HPOVStoragePool R1_FC
$sp = Get-HPOVServerProfile 'chef-web01'
New-HPOVServerProfileAttachVolume -ServerProfile $sp -Name 'Chef Web01 Vol 2' -StoragePool $storagepool  | Wait-HPOVTaskComplete

</pre>
Attach a new 10Gb Ephemeral Volume to an existing Server Profile.


 <pre> -------------------------- EXAMPLE 6 --------------------------<p>
$sp = Get-HPOVServerProfile 'chef-web01'
Get-HPOVStorageVolume 'My New Volume 3' | New-HPOVServerProfileAttachVolume -ServerProfile $sp  | Wait-HPOVTaskComplete

</pre>
Attach an existing Storage Volume to a Server Profile.


 <pre> -------------------------- EXAMPLE 7 --------------------------<p>
$storagepool = Get-HPOVStoragePool R1_FC
$sp = Get-HPOVServerProfile 'My Server Profile'
New-HPOVServerProfileAttachVolume -Name 'My Server Profile Boot Vol' -ServerProfile $sp -StoragePool $storagepool -Bootable  | Wait-HPOVTaskComplete

</pre>
Add a bootable volume to an existing Server Profile.


 <pre> -------------------------- EXAMPLE 8 --------------------------<p>
$SVT = Get-HPOVStorageVolumeTemplate -Name StoreServe4-TPDD-SVT -ErrorAction Stop
$StorageVolumeObject = New-HPOVServerProfileAttachVolume -Name 'Template 3 Private Vol 1' -VolumeTemplate $SVT
</pre>
Create a new ephemeral storage volume attachment, using a storage volume template.



### Related Links

* [New-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfile)
* [Get-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServerProfile)
* [Save-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Save-HPOVServerProfile)
* [Get-HPOVStorageVolume](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageVolume)
* [Convert-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Convert-HPOVServerProfile)
* [Add-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVServer)
* [Convert-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Convert-HPOVServerProfile)
* [Copy-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Copy-HPOVServerProfile)
* [Get-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServer)
* [Get-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServerProfile)
* [New-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfile)
* [Remove-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVServer)
* [Remove-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVServerProfile)
* [Restart-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Restart-HPOVServer)
* [Save-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Save-HPOVServerProfile)
* [Set-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVServerProfile)
* [Start-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Start-HPOVServer)
* [Stop-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Stop-HPOVServer)
* [Update-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVServer)
* [Update-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVServerProfile)
* [Add-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVServer)
* [Convert-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Convert-HPOVServerProfile)
* [Copy-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Copy-HPOVServerProfile)
* [Get-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServer)
* [Get-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServerProfile)
* [New-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfile)
* [Remove-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVServer)
* [Remove-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVServerProfile)
* [Restart-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Restart-HPOVServer)
* [Save-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Save-HPOVServerProfile)
* [Set-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVServerProfile)
* [Start-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Start-HPOVServer)
* [Stop-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Stop-HPOVServer)
* [Update-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVServer)
* [Update-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVServerProfile)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## New-HPOVServerProfileAttachVolume
<p>
Create volume attachment for a server profile.

### SYNTAX
<p>
<pre><code>New-HPOVServerProfileAttachVolume [-Volume] &lt;Array&gt; [-VolumeID] &lt;Int32&gt; [-LunIdType] &lt;String&gt;[ [-BootVolume] &lt;SwitchParameter&gt;] [-TargetPortAssignment] &lt;&gt; [-TargetAddresses] &lt;&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume [-ServerProfile] &lt;Object&gt; [-Name] &lt;Object&gt; [-StoragePool] &lt;Object&gt; [-VolumeID] &lt;Int32&gt; [-StorageSystem] &lt;Object&gt; [-Capacity] &lt;Int64&gt;[ [-Full] &lt;SwitchParameter&gt;][ [-Permanent] &lt;SwitchParameter&gt;][ [-DataProtectionLevel] &lt;String&gt;] [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [-HostOStype] &lt;String&gt;[ [-BootVolume] &lt;SwitchParameter&gt;] [-TargetPortAssignment] &lt;&gt; [-TargetAddresses] &lt;&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume [-ServerProfile] &lt;Object&gt; [-Volume] &lt;Array&gt; [-VolumeID] &lt;Int32&gt; [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [-HostOStype] &lt;String&gt;[ [-BootVolume] &lt;SwitchParameter&gt;] [-TargetPortAssignment] &lt;&gt; [-TargetAddresses] &lt;&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume [-Name] &lt;Object&gt; [-StoragePool] &lt;Object&gt; [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [-VolumeID] &lt;Int32&gt; [-StorageSystem] &lt;Object&gt; [-Capacity] &lt;Int64&gt;[ [-Full] &lt;SwitchParameter&gt;][ [-Permanent] &lt;SwitchParameter&gt;][ [-DataProtectionLevel] &lt;String&gt;][ [-BootVolume] &lt;SwitchParameter&gt;] [-TargetPortAssignment] &lt;&gt; [-TargetAddresses] &lt;&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume [-Name] &lt;Object&gt; [-StoragePool] &lt;Object&gt; [-VolumeID] &lt;Int32&gt; [-StorageSystem] &lt;Object&gt; [-Capacity] &lt;Int64&gt;[ [-Full] &lt;SwitchParameter&gt;][ [-Permanent] &lt;SwitchParameter&gt;][ [-DataProtectionLevel] &lt;String&gt;] [-LunIdType] &lt;String&gt;[ [-BootVolume] &lt;SwitchParameter&gt;] [-TargetPortAssignment] &lt;&gt; [-TargetAddresses] &lt;&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>New-HPOVServerProfileAttachVolume [-Volume] &lt;Array&gt; [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [-VolumeID] &lt;Int32&gt;[ [-BootVolume] &lt;SwitchParameter&gt;] [-TargetPortAssignment] &lt;&gt; [-TargetAddresses] &lt;&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This Cmdlet will assist with creating a Storage Volume object to then attach to a new Server Profile being created (New-HPOVServerProfile), and attach either an existing Storage Volume (Get-HPOVStorageVolume) or new Ephemeral Volume to an existing Server Profile (Get-HPOVServerProfile).  If attempting to attach to an existing Server Profile, the HostOSType parameter is required, and will enable SAN Management within the Server Profile, if the Server Hardware resource supports the feature.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -BootVolume &lt;SwitchParameter&gt;<p>
Aliases [-Bootable]

Use to indicate this volume is a bootable device.  When using this parameter, the Server Profile's FC Connection(s) BootVolumeSource parameter set to 'ManagedVolume'.  
	
This parameter is only applicable with Private volumes.

<table><tbody><tr><td>Aliases</td><td>Bootable</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Capacity &lt;Int64&gt;<p>
The requested Ephemeral Volume storage capacity in GB.  e.g. 20 to specify 20GB.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -DataProtectionLevel &lt;String&gt;<p>
Specify the StoreVirtual protection level (aka Network RAID) for the volume.  Allowed values are:

	* NetworkRaid0None
	* NetworkRaid5SingleParity
	* NetworkRaid10Mirror2Way
	* NetworkRaid10Mirror3Way
	* NetworkRaid10Mirror4Way
	* NetworkRaid6DualParity


<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Full &lt;SwitchParameter&gt;<p>
Specify if the Ephemeral Volume provisioning type should be Thick. Default is Thin Volume.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -HostOStype &lt;String&gt;<p>
Aliases [-OS]

Specify the Host OS type, which will set the Host OS value when HP OneView creates the Host object on the Storage System.  This parameter is only necessary if the Server Profile object does not have SAN Management enabled.
	
Accepted values:

	* CitrixXen = "Citrix Xen Server 5.x/6.x"
	* AIX       = "AIX"
	* IBMVIO    = "IBM VIO Server"
	* RHEL4     = "RHE Linux (Pre RHEL 5)"
	* RHEL3     = "RHE Linux (Pre RHEL 5)"
	* RHEL      = "RHE Linux (5.x, 6.x)"
	* RHEV      = "RHE Virtualization (5.x, 6.x)"
	* VMware    = "ESX 4.x/5.x"
	* Win2k3    = "Windows 2003"
	* Win2k8    = "Windows 2008/2008 R2"
	* Win2k12   = "Windows 2012 / WS2012 R2"
	* OpenVMS   = "OpenVMS"
	* Egenera   = "Egenera"
	* Exanet    = "Exanet"
	* Solaris9  = "Solaris 9/10"
	* Solaris10 = "Solaris 9/10"
	* Solaris11 = "Solaris 11"
	* ONTAP     = "NetApp/ONTAP"
	* OEL       = "OE Linux UEK (5.x, 6.x)"
	* HPUX11iv1 = "HP-UX (11i v1, 11i v2)"
	* HPUX11iv2 = "HP-UX (11i v1, 11i v2)"
	* HPUX11iv3 = "HP-UX (11i v3)"
	* SUSE      = "SuSE (10.x, 11.x)"
	* SUSE9     = "SuSE Linux (Pre SLES 10)"
	* Inform    = "InForm"

<table><tbody><tr><td>Aliases</td><td>OS</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -LunID &lt;Int32&gt;<p>
The Host LUN ID numerical value that will be configured in the Volume export on the Storage System.  Accepted range: 0-254

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -LunIdType &lt;String&gt;<p>
Aliases [-type]
 Specify Auto or Manual for the LUN ID assignment type.  If Manual, use the -LunID parameter and provide a numerical value.

<table><tbody><tr><td>Aliases</td><td>type</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>Auto</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;Object&gt;<p>
Ephemeral Storage Volume resource name.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Permanent &lt;SwitchParameter&gt;<p>
Specify if the Ephemeral Volume should be permanent.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ServerProfile &lt;Object&gt;<p>
An existing Server Profile resource object from Get-HPOVServerProfile Cmdlet.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -StoragePool &lt;Object&gt;<p>
The Storage Resource Pool object to provision the Ephemeral Volume from.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -StorageSystem &lt;Object&gt;<p>
If provided a StoragePool Resource Name, you must provide the StorageSystem name value if there are multiple Storage Pool resources with the same name.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -TargetAddresses &lt;&gt;<p>


<table><tbody><tr><td>Aliases</td><td>wwpns</td></tr><tr><td>Required?</td><td></td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -TargetPortAssignment &lt;&gt;<p>


<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td></td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Volume &lt;Array&gt;<p>
The Volume Name, URI or Object to attach.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VolumeID &lt;Int32&gt;<p>
Aliases [-id]
The numeric identifier for this volume.  Does not pertain to exported LUN ID value on array.

<table><tbody><tr><td>Aliases</td><td>id</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>1</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.String**_

 Storage Volume Name or URI

 _**HPOneView.Storage.Volume [System.Management.Automation.PSCustomObject]**_

 Storage Volume Resource object



### Return Values

_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_

 

When attaching a one or more Storage Volumes to an existing Server Profile, an Appliance Async Task will be created

 _**HPOneView.Profile.SanVolume [System.Management.Automation.PSCustomObject]**_

 

Returns a storage volume attachment object which may be used during profile creation.  Returned resource:
 
 Example 1. Auto Host LUN ID
 id                     : 0
 lunType                : Auto
 volumeUri              : /rest/storage-volumes/{guid}
 volumeStoragePoolUri   : /rest/storage-pools/{guid}
 volumeStorageSystemUri : /rest/storage-systems/{guid}
 storagePaths           : {}
 isBootable             : False
 
 Example 2. Manual Host LUN ID
 id                     : 0
 lunType                : Manual
 volumeUri              : /rest/storage-volumes/{guid}
 volumeStoragePoolUri   : /rest/storage-pools/{guid}
 volumeStorageSystemUri : /rest/storage-systems/{guid}
 storagePaths           : {}
 lun                    : 10
 isBootable             : False
 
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
 isBootable                     : False



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
$attachVolume = New-HPOVServerProfileAttachVolume -volumeid 1 -volume Volume1
</pre>
Create a Volume Attach object that maps to the 'Volume1' storage volume with an Auto assigned Host LUN ID.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
$attachVolume = Get-HPOVStorageVolume Volume1 | New-HPOVServerProfileAttachVolume -volumeid 1
</pre>
Get the 'Volume1' Storage Volume via the Get-HPOVStorageVolume Cmdlet, and pipe the resource object to the Get-HPOVServerProfileAttachVolume Cmdlet.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
$attachVolume = Get-HPOVStorageVolume Volume1 | New-HPOVServerProfileAttachVolume -volumeid 1 -lunidtype manual -lunid 1
</pre>
Get the 'Volume1' Storage Volume via the Get-HPOVStorageVolume Cmdlet, and pipe the resource object to the Get-HPOVServerProfileAttachVolume Cmdlet, providing a manual Host LUN ID.


 <pre> -------------------------- EXAMPLE 4 --------------------------<p>
$volume1 = Get-HPOVStorageVolume Volume1 | New-HPOVServerProfileAttachVolume -volumeid 1
$volume2 = Get-HPOVStorageVolume SharedVolume1 | New-HPOVServerProfileAttachVolume -volumeid 2
$attachVolumes = @($volume1,$volume2)

</pre>
Get the 'Volume1' and 'SharedVolume1' Storage Volumes via the Get-HPOVStorageVolume Cmdlet, and pipe the resource objects to the Get-HPOVServerProfileAttachVolume Cmdlet, saving to $attachVolumes array.


 <pre> -------------------------- EXAMPLE 5 --------------------------<p>
$storagepool = Get-HPOVStoragePool R1_FC
$sp = Get-HPOVServerProfile 'chef-web01'
New-HPOVServerProfileAttachVolume -ServerProfile $sp -Name 'Chef Web01 Vol 2' -StoragePool $storagepool  | Wait-HPOVTaskComplete

</pre>
Attach a new 10Gb Ephemeral Volume to an existing Server Profile.


 <pre> -------------------------- EXAMPLE 6 --------------------------<p>
$sp = Get-HPOVServerProfile 'chef-web01'
Get-HPOVStorageVolume 'My New Volume 3' | New-HPOVServerProfileAttachVolume -ServerProfile $sp  | Wait-HPOVTaskComplete

</pre>
Attach an existing Storage Volume to a Server Profile.


 <pre> -------------------------- EXAMPLE 7 --------------------------<p>
$storagepool = Get-HPOVStoragePool R1_FC
$sp = Get-HPOVServerProfile 'My Server Profile'
New-HPOVServerProfileAttachVolume -Name 'My Server Profile Boot Vol' -ServerProfile $sp -StoragePool $storagepool -Bootable  | Wait-HPOVTaskComplete

</pre>
Add a bootable volume to an existing Server Profile.



### Related Links

* [New-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfile)
* [Get-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServerProfile)
* [Get-HPOVStorageVolume](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageVolume)


***
<div align=right><a href="#Top">Top</a></div>

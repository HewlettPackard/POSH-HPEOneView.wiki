<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

New-HPOVProfile

#### SYNOPSIS

Create or Import a Server Profile

#### SYNTAX
<pre><code>
New-HPOVProfile [-name] &lt;String&gt; [[-server] &lt;Object&gt;] [[-description] &lt;String&gt;] [[-connections] &lt;Array&gt;] [[-enclosureGroup] &lt;Object&gt;] [[-serverHardwareType] &lt;Object&gt;] [[-firmware] &lt;SwitchParameter&gt;] [[-baseline] &lt;Object&gt;] [[-forceInstallFirmware] &lt;SwitchParameter&gt;] [[-bios] &lt;SwitchParameter&gt;] [[-biosSettings] &lt;Array&gt;] [[-manageBoot] &lt;Boolean&gt;] [[-bootOrder] &lt;Array&gt;] [[-localstorage] &lt;SwitchParameter&gt;] [[-Initialize] &lt;SwitchParameter&gt;] [[-Bootable] &lt;SwitchParameter&gt;] [[-RaidLevel] &lt;String&gt;] [[-Affinity] &lt;String&gt;] [[-macAssignment] &lt;String&gt;] [[-wwnAssignment] &lt;String&gt;] [[-snAssignment] &lt;String&gt;] [&lt;CommonParameters&gt;]
</code></pre> <pre><code>
New-HPOVProfile [-name] &lt;String&gt; [[-server] &lt;Object&gt;] [[-description] &lt;String&gt;] [[-connections] &lt;Array&gt;] [[-enclosureGroup] &lt;Object&gt;] [[-serverHardwareType] &lt;Object&gt;] [[-firmware] &lt;SwitchParameter&gt;] [[-baseline] &lt;Object&gt;] [[-forceInstallFirmware] &lt;SwitchParameter&gt;] [[-bios] &lt;SwitchParameter&gt;] [[-biosSettings] &lt;Array&gt;] [[-manageBoot] &lt;Boolean&gt;] [[-bootOrder] &lt;Array&gt;] [[-localstorage] &lt;SwitchParameter&gt;] [[-Initialize] &lt;SwitchParameter&gt;] [[-Bootable] &lt;SwitchParameter&gt;] [[-RaidLevel] &lt;String&gt;] [-SANStorage] &lt;SwitchParameter&gt; [-HostOStype] &lt;String&gt; [-StorageVolume] &lt;Object&gt; [[-EvenPathDisabled] &lt;SwitchParameter&gt;] [[-OddPathDisabled] &lt;SwitchParameter&gt;] [[-Affinity] &lt;String&gt;] [[-macAssignment] &lt;String&gt;] [[-wwnAssignment] &lt;String&gt;] [[-snAssignment] &lt;String&gt;] [&lt;CommonParameters&gt;]
</code></pre> <pre><code>
New-HPOVProfile [-Import] &lt;SwitchParameter&gt; [-ProfileObj] &lt;Object&gt; [&lt;CommonParameters&gt;]
</code></pre>

#### DESCRIPTION
This cmdlet is used to create or import an HP OneView Server Profile.

A server profile is the configuration for a server instance. Server profiles capture the entire server configuration in one place, enabling you to consistently replicate new server profiles and to rapidly modify them to reflect changes in your data center.

A server profile includes:

    * Basic server identification information
    * Connectivity settings for Ethernet networks, network sets, and Fibre Channel networks
    * Firmware versions
    * Local storage settings
    * SAN storage settings
    * BIOS settings
    * Boot order
    * Physical or virtual UUIDs, MAC addresses, and WWN addresses

You can create an unassigned server profile that serves as a template. Typically, you capture best-practice configurations in a server profile template, and then copy and deploy instances as individual server profiles. Similar to virtual machine (VM) templates, profiles enable you to create a provisioning baseline for server hardware types in an enclosure.

When you create a server profile, it is designated for a server hardware type and enclosure group (for server blades), whether the profile is assigned or unassigned.

#### PARAMETERS
`-name <String>`

The name of the server profile resource to be created. 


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
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-server [<Object>]`

The server hardware resource where the new profile is to be applied.  This is normally retrieved with a 'Get-HPOVServer' call, and the Server state property should be "NoProfileApplied".  Can also be the Server Hardware name or URI. 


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
<td>unassigned </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-description [<String>]`

Optional description for this server profile. 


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
<td>3</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-connections [<Array>]`

The network connections that are to be part of this new server profile.  This an array of profile conneciton objects which may be created with 'New-HPOVProfileConnection'. 

  
 Expected Connection Format: 
  
 [System.Array] @( 
 [PsCustomObject]@{ 
 [System.Int]id - Connection ID. Valid 1-64.  A 0 value is allowed, but means Auto Connection ID assignment. 
 [System.String]function - Ethernet or FibreChannel. 
 [System.String]networkUri - URI to the Network resource. 
 [System.String]portId - Auto or the specific Port ID. For FlexLOMs, the valid portId prefix will be "Flb", and Mezzanine would be "Mezz". 
   						Ex. FlexNIC 1a interface would be "Flb 1:1a" 
   						Ex. Mezzanine 2, FlexNIC 2c interface would be "Mezz 2:2c" 
 [System.Int32]requestedMpbs - Requested bandwidth in Mbps. 
 [System.Collections.Hashtable]boot - Nested Hashtable 
 @{ 
 [System.String]priority - Boot priority for this connection. Can be used with Ethernet or FC connections.  Allowed values: 
   								 NotBootable 
   								 Primary 
   								 Secondary 
 [System.Array]targets - Array of FC boot targets (only 1 entry is allowed) 
   			@( 
   				[System.String]arrayWwpn - Target WWPN of storage array. 
   				[System.String]lun - Boot LUN ID 
   			 
   			) 
 } 
   [System.String]macType - Allowed values: 
   						 Physical 
   						 UserDefined 
   						 Virtual 
   [System.String]mac - UserDefined MAC Address.  Required for custom MAC and FCoE WWPN addresses. 
   [System.String]wwpnType - Allowed values: 
   						 Physical 
   						 UserDefined 
   						 Virtual 
   [System.String]wwpn - UserDefined WWPN Address 
   [System.String]wwnn - UserDefined WWNN Address 
 } 
 ) 
  
 Default: No connections 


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
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>@() </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-enclosureGroup [<Object>]`

Aliases [-eg] 

 The Enclosure Group resource the Server Profile will be bound to.  Only required when Server value is "Unassigned". 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-serverHardwareType [<Object>]`

Aliases [-sht] 

 The Server Hardware Type reource the Server Profile will be bound to.  Only required when Server value is "Unassigned". 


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
<td>6</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-firmware [<SwitchParameter>]`

Enable Firmware Management.  Cannot be enabled with Server Hardware Type does not support Firmware Management (i.e. BL G7 servers.) 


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

 `-baseline [<Object>]`

Firmware baseline to assign.  Can be either Baseline Name or URI. 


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

 `-forceInstallFirmware [<SwitchParameter>]`

Using this parameter will force the bundled firmware components to install when the Server Profile is applied to a server.  This will downgrade firmware if the component firmware is newer than what the SPP Baseline contains. 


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

 `-bios [<SwitchParameter>]`

Enable BIOS Settings Management.  Cannot be enabled with Server Hardware Type does not support BIOS Management (i.e. BL G7 servers.) 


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

 `-biosSettings [<Array>]`

BIOS Settings that are to be managed.  You can get the BIOS settings available from Get-HPOVServerHarwareType and the returned biosSettings property. 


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
<td>@() </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-manageBoot [<Boolean>]`

Aliases [-boot] 

  
 Enable Boot Order Management.  Also required for Connection boot enablement.  If this is disabled ($False), then PXE or FC BfS settings are disabled within the entire Server Profile. 
  
 Default: $True 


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
<td>True </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-bootOrder [<Array>]`

Boot Order settings to be managed. 

  
 Defines the order in which boot will be attempted on the available devices. For Gen7 and Gen8 server hardware the possible values are 'CD', 'Floppy', 'USB', 'HardDisk', and 'PXE'. 
  
 Default Boot Order: ‘CD’,’Floppy’,’USB’,’HardDisk’,’PXE’ 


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
<td>@(‘CD’,’Floppy’,’USB’,’HardDisk’,’PXE’) </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-localstorage [<SwitchParameter>]`

Enable local storage settings to be managed on the server.  Will only enable embedded Smart Array controller management. 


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

 `-Initialize [<SwitchParameter>]`

Indicates whether the local storage controller should be reset to factory defaults before applying the local storage settings from the server profile. 

  
 *************   ************* 
 ***WARNING*** Setting this will overwrite an existing logical disk if present, and without further warning. ***WARNING*** 
 *************   ************* 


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

 `-Bootable [<SwitchParameter>]`

Indicates if the logical drive is bootable or not. 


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

 `-RaidLevel [<String>]`

RAID level of the logical drive.  Local Smart Array controller must support the required RAID level with the appropriate amount of drives. 

  
 Allowed parameter values: 
  
 * None 
 * Raid0 
 * Raid1 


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

 `-SANStorage <SwitchParameter>`

Optional.  Enable SAN Storage Management within the Server Profile. 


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
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-HostOStype <String>`

Aliases [-OS] 

  
 Optional. Specify the Host OS type, which will set the Host OS value when HP OneView created the Host object on the Storage System.  Accepted values: 
  
 * CitrixXen = "Citrix Xen Server 5.x/6.x" 
 * AIX = "AIX" 
 * IBMVIO = "IBM VIO Server" 
 * RHEL4 = "RHE Linux (Pre RHEL 5)" 
 * RHEL3 = "RHE Linux (Pre RHEL 5)" 
 * RHEL = "RHE Linux (5.x, 6.x)" 
 * RHEV = "RHE Virtualization (5.x, 6.x)" 
 * VMware = "ESX 4.x/5.x" 
 * Win2k3 = "Windows 2003" 
 * Win2k8 = "Windows 2008/2008 R2" 
 * Win2k12 = "Windows 2012 / WS2012 R2" 
 * OpenVMS = "OpenVMS" 
 * Egenera = "Egenera" 
 * Exanet = "Exanet" 
 * Solaris9 = "Solaris 9/10" 
 * Solaris10 = "Solaris 9/10" 
 * Solaris11 = "Solaris 11" 
 * ONTAP = "NetApp/ONTAP" 
 * OEL = "OE Linux UEK (5.x, 6.x)" 
 * HPUX11iv1 = "HP-UX (11i v1, 11i v2)" 
 * HPUX11iv2 = "HP-UX (11i v1, 11i v2)" 
 * HPUX11iv3 = "HP-UX (11i v3)" 
 * SUSE = "SuSE (10.x, 11.x)" 
 * SUSE9 = "SuSE Linux (Pre SLES 10)" 
 * Inform = "InForm" 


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

 `-StorageVolume <Object>`

Optional. Array of Storage Volume resources to attach.  Can be created by using the New-HPOVProfileAttachVolume cmdlet.  This parameter does not accept a Storage Volume resource from the Get-HPOVStorageVolume cmdlet. 

  
 The format of the Storage Volume resource should be a PsCustomObject PowerShell resource with the following keys and values: 
  
 [PsCustomObject]@{ 
 [System.Int]id - Valid Host LUN ID 0-254 
 [System.String]lunType - Auto or Manual 
 [System.String]volumeUri - URI to Storage Volume that has been created and not assigned to another 
    Server Profile if it is a Private Volume. 
 [System.String]volumeStoragePoolUri - URI to HP OneView managed Storage Pool 
 [System.String]volumeStorageSystemUri - URI to HP OneView managed Storage System 
 [System.Array]storagePaths - Array specifying the Profile FC Connection ID associated with the path 
  to the attached volume, and if the path is enabled or disabled. 
 @( 
 [System.Int]connectionId - FC Connection ID.  If using New-HPOVProfileAttachVolume helper cmdlet, 
    New-HPOVProfile will automatically determine the FC connection ID. 
 [System.Boolean]isEnabled - Enable or disable the path 
 ) 
 } 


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

 `-EvenPathDisabled [<SwitchParameter>]`

Aliases [-even] 

  
 Enable to disable even paths in the attached storage volume(s). 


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

 `-OddPathDisabled [<SwitchParameter>]`

Aliases [-odd] 

  
 Enable to disable odd paths in the attached storage volume(s). 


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

 `-Affinity [<String>]`

In a server profile, the Affinity control sets the remove-and-replace behavior for blade servers. If you apply a server profile to a blade server and the server is subsequently removed from the device bay, the Affinity setting controls whether the server profile is reapplied when you insert a server blade into the empty bay. Server profiles for rack servers do not have affinity. 

  
 Accepted values are either 'DeviceBay' or 'DeviceBay+SH'.  Default is 'DeviceBay'. 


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
<td>DeviceBay </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-macAssignment [<String>]`

Optional setting for MAC address assignment.  May be Virtual or Physical. 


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
<td>Virtual </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-wwnAssignment [<String>]`

Optional setting for WWN assignment.  May be Virtual or Physical. 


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
<td>Virtual </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-snAssignment [<String>]`

Optional setting for serial number and UUID assignment.  May be Virtual or Physical. 

  
 Default: Virtual serial number and UUID assignment 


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
<td>Virtual </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-Import <SwitchParameter>`

Switch to import Server Profile JSON object or file. 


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
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-ProfileObj <Object>`

Aliases [-location, -file] 

 Source Server Profile JSON object or file. 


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

 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_System.String_

    The full path to the Server Profile JSON export file. 
_System.Management.Automation.PSCustomObject_

    Server Profile resource object from Get-Content by reading from a JSON file.

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

    If successful returns a task resource which may be polled to follow the progress of the profile creation.  Otherwise, a request validation error will be returned.

    

#### RELATED LINKS

* [Get-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVServer) 
* [Copy-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/Copy-HPOVProfile) 
* [Remove-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVProfile) 
* [Get-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVEnclosure) 
* [Get-HPOVServerHardwareType] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVServerHardwareType) 
* [New-HPOVProfileConnection] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVProfileConnection) 
* [Get-HPOVProfileConnectionList] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVProfileConnectionList) 
* [New-HPOVProfileAttachVolume] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVProfileAttachVolume) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/Wait-HPOVTaskComplete)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $svr = Get-HPOVServer "ServerA"
PS C:\> New-HPOVProfile -name "Profile 1" -server $svr | Wait-HPOVTaskComplete


</pre></code>
Create a simple profile for 'ServerA', and wait for it to be applied.
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $profileName = "HP ProLiant BL460 Gen8 Profile Template"
PS C:\> $net1 = Get-HPOVNetwork "Net-41-A"
PS C:\> $con1 = New-HPOVProfileConnection -network $net1 -connectionType Ethernet -connectionId 1
PS C:\> $net2 = Get-HPOVNetwork "Net-41-B"
PS C:\> $con2 = New-HPOVProfileConnection -network $net2 -connectionType Ethernet -connectionId 2
PS C:\> $conList = @($con1, $con2)
PS C:\> $bl460SHT = Get-HPOVServerHardwareTypes -name "BL460c Gen8 1"
PS C:\> $eg = Get-HPOVEnclosureGroup "Default EG1"
PS C:\> $params = @{
>>    name               = $profileName;
>>    server             = "unassigned";
>>    serverHardwareType = $bl460SHT;
>>    enclosureGroup     = $eg;
>>    connections        = $conList
>>}
>>
PS C:\> New-HPOVProfile @params | Wait-HPOVTaskComplete


</pre></code>
Create a BL Gen8 Server Profile template, and pipe to Wait-HPOVTaskComplete.
 
<pre><code>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $net41 = Get-HPOVNetwork "Net-41"
PS C:\> $con41 = New-HPOVProfileConnection -network $net41 -connectionType Ethernet -connectionId 1
PS C:\> $net42 = Get-HPOVNetwork "Net-42"
PS C:\> $con42 = New-HPOVProfileConnection -network $net42 -connectionType Ethernet -connectionId 2
PS C:\> $conList = @($con41, $con42)
PS C:\> $task = New-HPOVProfile -name $profileName -server "unassigned" -serverHardwareType "bl460c Gen8 1" -enclosureGroup "Production Encl Grp1" -connections $conList
PS C:\> Wait-HPOVTaskComplete -taskUri $task.uri


</pre></code>
Create a profile which includes networks 'Net-41' and 'Net-42'.
 
<pre><code>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> $bl460SHT = Get-HPOVServerHardwareTypes -name "BL460c Gen8 1"
PS C:\> $enclosuregroup = Get-HPOVEnclosureGroup "Production EG1"
PS C:\> $net41 = Get-HPOVNetwork "Net-41"
PS C:\> $con41 = New-HPOVProfileConnection -id 1 -type Ethernet -network $net41
PS C:\> $net42 = Get-HPOVNetwork "Net-42"
PS C:\> $con42 = New-HPOVProfileConnection -id 2 -type Ethernet -network $net42
PS C:\> $fcneta = Get-HPOVNetwork "fabric a"
PS C:\> $con3 = New-HPOVProfileConnection -id 3 -type FibreChannel -network $fcneta -bootable -priority Primary -arrayWWPn "21:11:00:02:AC:00:72:03" -LUN 0
PS C:\> $fcnetb = Get-HPOVNetwork "fabric b"
PS C:\> $con4 = New-HPOVProfileConnection -id 4 -type FibreChannel -network $fcnetb -bootable -priority Secondary -arrayWWPn "22:12:00:02:AC:00:72:03" -LUN 0
PS C:\> $conList = @($con41, $con42, $fcneta, $fcnetb)


</pre></code>
Create a profile which includes networks 'Net-41' and 'Net-42', adds FC Connections for BfS.
 
<pre><code>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> $bl460SHT = Get-HPOVServerHardwareType -name "BL460c Gen8 1"
PS C:\> $enclosuregroup = Get-HPOVEnclosureGroup "Production EG1"
PS C:\> $net41 = Get-HPOVNetwork "Net-41"
PS C:\> $con41 = New-HPOVProfileConnection 1 Ethernet $net41
PS C:\> $net42 = Get-HPOVNetwork "Net-42"
PS C:\> $con42 = New-HPOVProfileConnection -connectionID 2 -connectionType Ethernet -network $net42
PS C:\> $conList = @($con41, $con42)
PS C:\> $volume1 = Get-HPOVStorageVolume Volume1 | New-HPOVProfileAttachVolume -volumeid 1
PS C:\> $volume2 = Get-HPOVStorageVolume SharedVolume1 | New-HPOVProfileAttachVolume -volumeid 2
PS C:\> $attachVolumes = @($volume1,$volume2)
PS C:\> $task = New-HPOVProfile -name $profileName -server 'unassigned' -connections $conList -SANStorage -ostype VMware -StorageVolume $attachVolumes -sht $sht -eg $enclosuregroup


</pre></code>
Create a profile which includes networks 'Net-41' and 'Net-42', and attaches two storage volumes.
 
<pre><code>-------------------------- EXAMPLE 6 --------------------------
        
PS C:\> $bl460SHT = Get-HPOVServerHardwareType -name "BL460c Gen8 1"
PS C:\> #display the BL460 Gen8 BIOS Settings
PS C:\> $bl460SHT.biosSettings
PS C:\> #Set HP Power Profile (ID 210) to Maximum Performance and HP Power Regulator (ID 140) to HP Static High Performance Mode.
PS C:\> $bl460bios = @(@{id=210;value=3},@{id=140;value=3})
PS C:\> $net41 = Get-HPOVNetwork "Net-41"
PS C:\> $con41 = New-HPOVProfileConnection 1 Ethernet $net41
PS C:\> $net42 = Get-HPOVNetwork "Net-42"
PS C:\> $con42 = New-HPOVProfileConnection -connectionID 2 -connectionType Ethernet -network $net42
PS C:\> $conList = @($con41, $con42)
PS C:\> $task = New-HPOVProfile -name $profileName -server $server -connections $conList -boot -bootorder @("PXE","HardDisk","CD","Floppy","USB") -bios -biossettings $bl460bios
PS C:\> Wait-HPOVTaskComplete -taskUri $task.uri


</pre></code>
Create a profile which includes networks 'Net-41' and 'Net-42', sets the boot order, and sets the BIOS.
 
<pre><code>-------------------------- EXAMPLE 7 --------------------------
        
PS C:\> New-HPOVProfile -import -file C:\profiles\ServerProfile1.json

</pre></code>
Basic Server Profile import.
 
<pre><code>-------------------------- EXAMPLE 8 --------------------------
        
PS C:\> (Get-Content C:\profiles\ServerProfile1.json) -join "`n" | New-HPOVProfile -import

</pre></code>
Read the contents from ServerProfile1.json, join each line into a single object, and pipe to New-HPOVProfile to import.
 
<pre><code>-------------------------- EXAMPLE 9 --------------------------
        
PS C:\> $jsonProfiles = Get-ChildItem C:\profiles\*.json
PS C:\> $jsonProfiles | foreach-object { New-HPOVProfile -import -file $_.fullname }


</pre></code>
Retrieve list of all JSON files in C:\profiles, then pass each file and its full path to New-HPOVProfile.

            
            
***
<div align=right><a href="#Top">Top</a></div>


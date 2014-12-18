
<a name="top"></a>

#### <a href="#110">Library Version 1.10</a>
#### <a href="#120">Library Version 1.20</a>

<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVProfile

#### SYNOPSIS

Retrieve Server Profile resource(s).

#### SYNTAX

<pre><code>Get-HPOVProfile [[-name] &lt;String&gt;] [[-Unassigned] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre> 

<pre><code>Get-HPOVProfile [[-name] &lt;String&gt;] [[-Unassigned] &lt;SwitchParameter&gt;] [-export] &lt;SwitchParameter&gt; [-location] &lt;String&gt; [&lt;CommonParameters&gt;]</code></pre> 

<pre><code>Get-HPOVProfile [[-name] &lt;String&gt;] [-detailed] &lt;SwitchParameter&gt; [&lt;CommonParameters&gt;]</code></pre> 

<pre><code>Get-HPOVProfile [[-name] &lt;String&gt;] [-List] &lt;SwitchParameter&gt; [[-Unassigned] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will obtain a collection of Server Profile resources, or a specific Server Profile the specified name. It returns all aspects of the Server Profile.

This will also provide the ability to export Server Profile objects to their own JSON encoded file.  All appliance unique properties (minus the Server Hardware Type, Enclosure Group, and Connection Network assignment) are removed.  Connection layout, assigned addresses, networks, bandwidth, BIOS, Boot Order, Firmware settings will all be retained.  Assigned Address types will change from Virtual to UserDefined in order to retain their assignment.

#### PARAMETERS

`-name [<String>]`

The name of the server profile resource to be returned.  All server profile resources will be returned if omitted.  Supports * wildcard character. 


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

 `-List <SwitchParameter>`

Aliases [-report] 

 Display report list of Server Profiles 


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

 `-detailed <SwitchParameter>`

Optional. Display a detailed report for all, filtered or a specific Server Profile resource. 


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

 `-Unassigned [<SwitchParameter>]`

Optional parameter that can be included with the List switch parameter to only display unassigned Server Profiles.  Can also be combined with the name parameter for Server Profile wildcard name search. 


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

 `-export <SwitchParameter>`

Aliases [-x] 

 Switch used to export Server Profile object to JSON encoded file. 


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

 `-location <String>`

Aliases [-save] 

 Location where to save the Server Profile 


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

 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

Single Server Profile

 
_System.Array_

Multiple Server Profiles

 
_The matching server profile resources._

#### RELATED LINKS

* [New-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVProfile) 
* [Copy-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/Copy-HPOVProfile) 
* [Remove-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVProfile)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $profiles = Get-HPOVProfile

</pre>
Return all the server profiles managed by the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $profile = Get-HPOVProfile "SA"

</pre>
Return the server profile resource with name "SA".
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $profiles = Get-HPOVProfile profile*

</pre>
Return server profile resources that match 'profile*'.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVProfile -list
Profile Name   Managing BIOS Managing Firmware Assigned      State
------------   ------------- ----------------- --------      -----
Copy of test 2         False             False Unassigned    Normal
Profile 11              True              True Encl1, bay 11 Normal
Profile 12             False             False Encl1, bay 12 Normal
Profile 13             False             False Encl1, bay 13 Normal
Profile 14             False             False Encl1, bay 14 Normal
Profile 15             False             False Encl1, bay 15 Normal
Profile 16             False             False Encl1, bay 16 Normal
Test 1                 False             False Unassigned    Normal
test 2                 False             False Encl1, bay 3  Normal
test 3                 False             False Unassigned    Normal


</pre>
Generate a list of all server profiles.
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> get-hpovprofile -name 'test 1' -list
Profile Name   Managing BIOS Managing Firmware Assigned      State
------------   ------------- ----------------- --------      -----
Test 1                 False             False Unassigned    Normal


</pre>
Generate a report of a specific server profile.
 
<pre>-------------------------- EXAMPLE 6 --------------------------
        
PS C:\> Get-HPOVProfile -list -unassigned
Profile Name   Managing BIOS Managing Firmware Assigned      State
------------   ------------- ----------------- --------      -----
Copy of test 2         False             False Unassigned    Normal
Test 1                 False             False Unassigned    Normal
test 3                 False             False Unassigned    Normal


</pre>
Generate a list of all Unassigned server profiles.
 
<pre>-------------------------- EXAMPLE 7 --------------------------
        
PS C:\> Get-HPOVProfile "HyperV Bay 1" -detailed
Name         Server Hardware Type Enclosure Group Assigned      Server Affinity State  Status
----         -------------------- --------------- --------      --------------- -----  ------
HyperV Bay 1 BL460c Gen8 1        Lab EG 1        POD-21, bay 1 Device bay      Normal OK



Manage BIOS Manage Boot Order Manage Firmware Serial Number  UUID
----------- ----------------- --------------- -------------  ----
True        True              True            VCGN803004 (v) 9ae33180-8f0d-40bd-9987-b5b3584d9341 (v)



Firmware Baseline
-----------------
HP Service Pack for ProLiant version 2014.06.0



ID Type         Network        Requested BW Maximum BW Boot        Port ID   Address
-- ----         -------        ------------ ---------- ----        -------   -------
1  Ethernet     VLAN_10        1 Gbps       10 Gbps    Primary     Flb 1:1-a MAC 16:34:FE:00:00:1C (V)
2  Ethernet     VLAN_10        1 Gbps       10 Gbps    Secondary   Flb 1:2-a MAC 16:34:FE:00:00:1D (V)
3  Ethernet     VLAN_20        2.5 Gbps     10 Gbps    NotBootable Flb 1:1-c MAC 16:34:FE:00:00:1E (V)
4  Ethernet     VLAN_20        2.5 Gbps     10 Gbps    NotBootable Flb 1:2-c MAC 16:34:FE:00:00:1F (V)
5  Ethernet     VM DC Networks 2.5 Gbps     10 Gbps    NotBootable Flb 1:1-d MAC 16:34:FE:00:00:20 (V)
6  Ethernet     VM DC Networks 2.5 Gbps     10 Gbps    NotBootable Flb 1:2-d MAC 16:34:FE:00:00:21 (V)
7  FibreChannel DirectAttach A 4 Gbps       10 Gbps    NotBootable Flb 1:1-b MAC 16:34:FE:00:00:22 (V)
                                                                             WWNN 10:00:96:3b:25:00:00:11 (v)
                                                                             WWPN 10:00:96:3b:25:00:00:10 (v)
8  FibreChannel DirectAttach B 4 Gbps       10 Gbps    NotBootable Flb 1:2-b MAC 16:34:FE:00:00:23 (V)
                                                                             WWNN 10:00:96:3b:25:00:00:13 (v)
                                                                             WWPN 10:00:96:3b:25:00:00:12 (v)



Manage Local Storage Initialize Disk Logical Disk
-------------------- --------------- ------------
True                 False



Manage SAN Storage Host OS Type
------------------ ------------
True               Windows 2012 / WS2012 R2



Volume ID Status Volume Name             LUN  Pool               Size   Provisioning Sharing
--------- ------ -----------             ---  ----               ----   ------------ -------
1         OK     Hypervisor Shared Vol 1 Auto HPNetworking_R1_FC 500 GB Thin         Shared



     Connection ID Fabric         Initiator               Target                  Enabled
     ------------- ------         ---------               ------                  -------
     7             DirectAttach A 10:00:96:3b:25:00:00:10 20:23:00:02:AC:00:15:2C True
     8             DirectAttach B 10:00:96:3b:25:00:00:12 21:23:00:02:AC:00:15:2C True




Volume ID Status Volume Name             LUN  Pool               Size   Provisioning Sharing
--------- ------ -----------             ---  ----               ----   ------------ -------
2         OK     Hypervisor Shared Vol 2 Auto HPNetworking_R1_FC 500 GB Thin         Shared



     Connection ID Fabric         Initiator               Target                  Enabled
     ------------- ------         ---------               ------                  -------
     7             DirectAttach A 10:00:96:3b:25:00:00:10 20:23:00:02:AC:00:15:2C True
     8             DirectAttach B 10:00:96:3b:25:00:00:12 21:23:00:02:AC:00:15:2C True




Volume ID Status Volume Name             LUN  Pool               Size   Provisioning Sharing
--------- ------ -----------             ---  ----               ----   ------------ -------
3         OK     Hypervisor Shared Vol 3 Auto HPNetworking_R1_FC 500 GB Thin         Shared



     Connection ID Fabric         Initiator               Target                  Enabled
     ------------- ------         ---------               ------                  -------
     7             DirectAttach A 10:00:96:3b:25:00:00:10 20:23:00:02:AC:00:15:2C True
     8             DirectAttach B 10:00:96:3b:25:00:00:12 21:23:00:02:AC:00:15:2C True



Boot Order
----------
1 CD
2 Floppy
3 USB
4 HardDisk
5 PXE


BIOS Category    : Power Management Options
Setting Name     : HP Power Profile
Configured Value : Maximum Performance

BIOS Category    : Power Management Options
Setting Name     : HP Power Regulator
Configured Value : HP Static High Performance Mode

BIOS Category    : Power Management Options/Advanced Power Management Options
Setting Name     : DIMM Voltage Preference
Configured Value : Optimized for Performance

BIOS Category    : Power Management Options/Advanced Power Management Options
Setting Name     : Energy/Performance Bias
Configured Value : Maximum Performance

BIOS Category    : Power Management Options/Advanced Power Management Options
Setting Name     : Intel QPI Link Power Management
Configured Value : Disabled

BIOS Category    : Power Management Options/Advanced Power Management Options
Setting Name     : Minimum Processor Idle Power Core State
Configured Value : No C-states

BIOS Category    : Power Management Options/Advanced Power Management Options
Setting Name     : Minimum Processor Idle Power Package State
Configured Value : No Package State



----------------------------------------------------------------------


</pre>
Get detailed report of the 'HyperV Bay 1' Server Profile.
 
<pre>-------------------------- EXAMPLE 8 --------------------------
        
PS C:\> Get-HPOVProfile -export -location c:\profiles

</pre>
Save all Server Profile objects to their own backup file to C:\profiles.
 
<pre>-------------------------- EXAMPLE 9 --------------------------
        
PS C:\> Get-HPOVProfile -name Profile1 -export -location c:\profiles

</pre>
Save Profile1 Server Profile object to its own backup file in C:\profiles.

            
            
***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVProfile

#### SYNOPSIS

Retrieve Server Profile resource(s).

#### SYNTAX

<pre><code>Get-HPOVProfile [[-name] &lt;String&gt;] [[-Unassigned] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre> 

<pre><code>Get-HPOVProfile [[-name] &lt;String&gt;] [[-Unassigned] &lt;SwitchParameter&gt;] [-export] &lt;SwitchParameter&gt; [-location] &lt;String&gt; [&lt;CommonParameters&gt;]</code></pre> 

<pre><code>Get-HPOVProfile [[-name] &lt;String&gt;] [-List] &lt;SwitchParameter&gt; [[-Unassigned] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will obtain a collection of Server Profile resources, or a specific Server Profile the specified name. It returns all aspects of the Server Profile.

This will also provide the ability to export Server Profile objects to their own JSON encoded file.  All appliance unique properties (minus the Server Hardware Type, Enclosure Group, and Connection Network assignment) are removed.  Connection layout, assigned addresses, networks, bandwidth, BIOS, Boot Order, Firmware settings will all be retained.  Assigned Address types will change from Virtual to UserDefined in order to retain their assignment.

#### PARAMETERS

`-name [<String>]`

The name of the server profile resource to be returned.  All server profile resources will be returned if omitted.  Supports * wildcard character. 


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

 `-List <SwitchParameter>`

Aliases [-report] 

 Display report list of Server Profiles 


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

 `-Unassigned [<SwitchParameter>]`

Optional parameter that can be included with the List switch parameter to only display unassigned Server Profiles.  Can also be combined with the name parameter for Server Profile wildcard name search. 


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

 `-export <SwitchParameter>`

Aliases [-x] 

 Switch used to export Server Profile object to JSON encoded file. 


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

 `-location <String>`

Aliases [-save] 

 Location where to save the Server Profile 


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

 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

Single Server Profile

 
_System.Array_

Multiple Server Profiles

 
_The matching server profile resources._

#### RELATED LINKS

* [New-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVProfile) 
* [Copy-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/Copy-HPOVProfile) 
* [Remove-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVProfile)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $profiles = Get-HPOVProfile

</pre>
Return all the server profiles managed by the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $profile = Get-HPOVProfile "SA"

</pre>
Return the server profile resource with name "SA".
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $profiles = Get-HPOVProfile profile*

</pre>
Return server profile resources that match 'profile*'.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVProfile -list
Profile Name   Managing BIOS Managing Firmware Assigned      State
------------   ------------- ----------------- --------      -----
Copy of test 2         False             False Unassigned    Normal
Profile 11              True              True Encl1, bay 11 Normal
Profile 12             False             False Encl1, bay 12 Normal
Profile 13             False             False Encl1, bay 13 Normal
Profile 14             False             False Encl1, bay 14 Normal
Profile 15             False             False Encl1, bay 15 Normal
Profile 16             False             False Encl1, bay 16 Normal
Test 1                 False             False Unassigned    Normal
test 2                 False             False Encl1, bay 3  Normal
test 3                 False             False Unassigned    Normal


</pre>
Generate a list of all server profiles.
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> get-hpovprofile -name 'test 1' -list
Profile Name   Managing BIOS Managing Firmware Assigned      State
------------   ------------- ----------------- --------      -----
Test 1                 False             False Unassigned    Normal


</pre>
Generate a report of a specific server profile.
 
<pre>-------------------------- EXAMPLE 6 --------------------------
        
PS C:\> Get-HPOVProfile -list -unassigned
Profile Name   Managing BIOS Managing Firmware Assigned      State
------------   ------------- ----------------- --------      -----
Copy of test 2         False             False Unassigned    Normal
Test 1                 False             False Unassigned    Normal
test 3                 False             False Unassigned    Normal


</pre>
Generate a list of all Unassigned server profiles.
 
<pre>-------------------------- EXAMPLE 7 --------------------------
        
PS C:\> Get-HPOVProfile -export -location c:\profiles

</pre>
Save all Server Profile objects to their own backup file to C:\profiles.
 
<pre>-------------------------- EXAMPLE 8 --------------------------
        
PS C:\> Get-HPOVProfile -name Profile1 -export -location c:\profiles

</pre>
Save Profile1 Server Profile object to its own backup file in C:\profiles.

            
            
***
<div align=right><a href="#Top">Top</a></div>



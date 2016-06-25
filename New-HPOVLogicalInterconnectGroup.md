<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

New-HPOVLogicalInterconnectGroup

#### SYNOPSIS

Create new Logical Interconnect Group.

#### SYNTAX

<pre><code> New-HPOVLogicalInterconnectGroup [-Name] &lt;String&gt; [[-Bays] &lt;Hashtable&gt;] [[-EnableIgmpSnooping] &lt;Boolean&gt;] [[-IgmpIdleTimeoutInterval] &lt;Int32&gt;] [[-EnableFastMacCacheFailover] &lt;Boolean&gt;] [[-MacRefreshInterval] &lt;Int32&gt;] [[-EnableNetworkLoopProtection] &lt;Boolean&gt;] [[-EnablePauseFloodProtection] &lt;Boolean&gt;] [[-SNMP] &lt;Object&gt;] [[-InternalNetworks] &lt;Array&gt;] [[-QosConfiguration] &lt;Object&gt;] [[-EnableLLDPTagging] &lt;Boolean&gt;] [[-EnableEnhancedLLDPTLV] &lt;Boolean&gt;] [[-ApplianceConnection] &lt;Object&gt;] [[-Async] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVLogicalInterconnectGroup [[-ApplianceConnection] &lt;Object&gt;] [-Import] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet provides the ability to create a Logical Interconnect Group.  Bays 1 and 2 are required, and need to be identical.

#### PARAMETERS


`-Name <String>`

	The Logical Interconnect Group Name 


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


`-Bays [<Hashtable>]`

	A [System.Collections.Hashtable] value of each Interconnect Bay.  Accepted values are: 

  
 * FlexFabric - HP VC FlexFabric 10Gb/24-Port Module 
 * Flex10 - HP VC Flex-10 Enet Module 
 * Flex1010D  - HP VC Flex-10/10D Module 
 * Flex2040f8 - HP VC FlexFabric-20/40 F8 Module 
 * VCFC20 - HP VC 8Gb 20-Port FC Module 
 * VCFC24 - HP VC 8Gb 24-Port FC Module 
 * FEX- Cisco Fabric Extender for HP BladeSystem 
 		 
 E.g. @{1 = "Flex10";2 = "Flex10";3 = "FlexFabric";4 = "Flexfabric";5 = "";6 = "";7 = "";8 = "";} 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-EnableIgmpSnooping [<Boolean>]`

	The IGMP snooping feature allows interconnects to monitor the IGMP IP multicast membership activities and configure hardware Layer 2 switching behavior of multicast traffic to optimize network resource usage. Currently, only IGMP v1 and v2 (RFC 2236) are supported. 

 		 
 Default value: Disabled 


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
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-IgmpIdleTimeoutInterval [<Int32>]`

	The Group Membership Interval value, as specified by the IGMP v2 specification (RFC 2236).  For optimum network resource usage, set the timeout interval to match your network's multicast router settings. 

 		 
 Data type:  Numeric; unit of measure is seconds 
 Default value:  260 
 Required: Yes, if IGMP snooping is enabled 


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
<td>260 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-EnableFastMacCacheFailover [<Boolean>]`

	When an uplink that was in standby mode becomes active, it can take several minutes for external Ethernet interconnects to recognize that the server blades can now be reached on this newly active connection.  Enabling Fast MAC Cache Failover causes Ethernet packets to be transmitted on the newly active connection, which enables the external Ethernet interconnects to identify the new connection (and update their MAC caches).  The transmission sequence is repeated a few times at the MAC refresh interval and completes in about 1 minute. 

  
 Default value:  Enabled 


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
<td>True </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-MacRefreshInterval [<Int32>]`

	The time interval at which MAC caches are refreshed 

 		 
 Data type:  Numeric; unit of measure is seconds 
 Default value: 5 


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
<td>5 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-EnableNetworkLoopProtection [<Boolean>]`

	Aliases [-LoopProtect] 

 Enables or disables network loop protection. 
  
 Network loop protection: 
  
 The loop protection feature enables detection of loops on downlink ports, which can be Flex-10 logical ports or physical ports. The feature applies when Device Control Channel (DCC) protocol is running on the Flex-10 port. If DCC is not available, the feature applies to the physical downlink port. 
  
 Network loop protection uses two methods to detect loops: 
  
 1. It periodically injects a special probe frame into the VC domain and monitors downlink ports for the looped back probe frame. If this special probe frame is detected on downlink ports, the port is considered to cause the loop condition. 
  
 2. It monitors and intercepts common loop detection frames used in other switches. In network environments where the upstream switches send loop detection frames, the VC interconnects must ensure that any downlink loops do not cause these frames to be sent back to the uplink ports. Even though the probe frames ensure loops are detected, there is a small time window depending on the probe frame transmission interval in which the loop detection frames from the external switch might loop through down link ports and reach uplink ports. By intercepting the external loop detection frames on downlinks, the possibility of triggering loop protection on the upstream switch is eliminated. When network loop protection is enabled, VC interconnects intercept loop detection frames from various switch vendors, such as Cisco and HP Networking. 
  
 When the network loop protection feature is enabled, any probe frame or other supported loop detection frame received on a downlink port is considered to be causing the network loop, and the port is disabled immediately until an administrative action is taken. The administrative action involves resolving the loop condition and clearing the loop protection error condition. The loop detected status on a port can be cleared by un-assigning all networks from the profile connect corresponding to the port in the loop detected state. 
  
 The SNMP agent supports trap generation when a loop condition is detected or cleared. 
  
 Default value: Enabled 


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
<td>7</td></tr>
<tr>
<td>Default value</td>
<td>True </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-EnablePauseFloodProtection [<Boolean>]`

	Aliases [-PauseProtect] 

 Enables or disables pause flood protection. 
  
 Pause flood protection: 
  
 Ethernet switch interfaces use pause frame based flow control mechanisms to control data flow. When a pause frame is received on a flow control enabled interface, the transmit operation is stopped for the pause duration specified in the pause frame. All other frames destined for this interface are queued up. If another pause frame is received before the previous pause timer expires, the pause timer is refreshed to the new pause duration value. If a steady stream of pause frames is received for extended periods of time, the transmit queue for that interface continues to grow until all queuing resources are exhausted. This condition severely impacts the switch operation on other interfaces. In addition, all protocol operations on the switch are impacted because of the inability to transmit protocol frames. Both port pause and priority-based pause frames can cause the same resource exhaustion condition. 
  
 VC interconnects provide the ability to monitor server downlink ports for pause flood conditions and take protective action by disabling the port. The default polling interval is 10 seconds and is not customer configurable. The SNMP agent supports trap generation when a pause flood condition is detected or cleared. 
  
 This feature operates at the physical port level. When a pause flood condition is detected on a Flex-10 physical port, all Flex-10 logical ports associated with physical ports are disabled. When the pause flood protection feature is enabled, this feature detects pause flood conditions on server downlink ports and disables the port. The port remains disabled until an administrative action is taken. The administrative action involves the following steps: 
  
 1. Resolve the issue with the NIC on the server causing the continuous pause generation. This might include updating the NIC firmware and device drivers. 
  
 Rebooting the server might not clear the pause flood condition if the cause of the pause flood condition is in the NIC firmware. In this case, the server must be completely disconnected from the power source to reset the NIC firmware. 
  
 2. Re-enable the disabled ports on the VC interconnect modules. 
  
 Default value: Enabled 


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
<td>8</td></tr>
<tr>
<td>Default value</td>
<td>True </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-SNMP [<Object>]`

	SNMP Settings to define SNMP configruation.  Use New-HPOVSnmpConfiguration and New-HPOVSnmpTrapDestination Cmdlets to create the necessary SNMP Configuration object. 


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
<td>9</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-InternalNetworks [<Array>]`

	An Array collection of Networks that will be marked as Internal only. 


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
<td>10</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-QosConfiguration [<Object>]`

	Aliases [-qos, -QosConfig] 

 A collection of QOS configurations that are created using the New-HPOVQosConfig helper Cmdlet. 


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
<td>11</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-EnableLLDPTagging [<Boolean>]`

	When enabled, tagged LLDP frames are transmitted over downlink ports to server hardware. The management IP address of the interconnect in the lowest numbered bay location in the logical interconnect will be advertised as the LLDP management address TLV. 

  
 This parameter is only available for 2.00.07 or newer appliances. 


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


`-EnableEnhancedLLDPTLV [<Boolean>]`

	When enabled, the enclosure name and serial number are encapsulated in the Chassis ID TLV LLDPDU transmitted by interconnect uplink ports. 

  
 This parameter is only available for 2.00.07 or newer appliances. 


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


`-ApplianceConnection [<Object>]`

	Aliases [-Appliance] 

  
 Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). 
  
 Default Value: ${Global:ConnectedSessions} | ? Default 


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
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Async [<SwitchParameter>]`

	Return acepted Async task immediately without waiting for completion. The caller is expected to then monitor the completion of the task. 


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


`-Import <Object>`

	Specify JSON source file to create Logical Interconnect Group. 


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
_**System.Collections.Hashtable**_
 <p> Hashtable containing Interconnect Bay layout and associated interconnect module.
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Logical Interconnect Group creation async task
 <p>
#### RELATED LINKS

* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnectGroup) 
* [Remove-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLogicalInterconnectGroup) 
* [New-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVEnclosureGroup) 
* [New-HPOVQosConfig] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVQosConfig) 
* [New-HPOVQosTrafficClass] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVQosTrafficClass)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $Dest1 = New-HPOVSnmpTrapDestination -Destination mysnmpserver.domain.local -Community MyR3adcommun1ty -SnmpFormat SNMPv1 -TrapSeverities critical,warning
PS C:\> $Dest2 = New-HPOVSnmpTrapDestination 10.44.120.9 MyR3adcommun1ty SNMPv1 critical,warning legacy 'Other','PortStatus','PortThresholds' 'Other','PortStatus'
PS C:\> $SnmpConfig = New-HPOVSnmpConfiguration -ReadCommunity MyR3adC0mmun1ty -AccessList '10.44.120.9/32','172.20.148.0/22' -TrapDestinations $Dest1,$Dest2
PS C:\> $Bays = @{1 = "FlexFabric";2 = "FlexFabric"}
PS C:\> New-HPOVLogicalInterconnectGroup "FlexFabric Production 1" -bays $Bays -snmp $SnmpConfig


</pre>
Create a Logical Interconnect Group with VC FlexFabric modules in Bays 1 and 2, and SNMP Settings
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> New-HPOVLogicalInterconnectGroup -LIGName "Flex10/10D and FlexFabric Production 1" -bays @{1 = "Flex1010D";2 = "Flex1010D";3 = "FlexFabric";4 = "FlexFabric"} -enableIgmpSnooping $True -igmpIdleTimeoutInterval 300 -LoopProtect $True

</pre>
Create a Logical Interconnect Group with VC Flex10/10D in Bays 1 and 2, FlexFabric modules in Bays 3 and 4, Enable IGMP Snooping, IGMP Idle timeout and LoopProtect
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> New-HPOVLogicalInterconnectGroup -LIGName "Flex10/10D and FlexFabric Production 1" -bays @{1 = "Flex1010D";2 = "Flex1010D";3 = "FlexFabric";4 = "FlexFabric"} -enableIgmpSnooping $True -igmpIdleTimeoutInterval 300 -LoopProtect $True -EnableLLDPTagging $true -EnableEnhancedLLDPTLV $true

</pre>
Create a Logical Interconnect Group with VC Flex10/10D in Bays 1 and 2, FlexFabric modules in Bays 3 and 4, Enable IGMP Snooping, IGMP Idle timeout, LoopProtect and enable Enhanced LLDP support.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> New-HPOVLogicalInterconnectGroup -import c:\dir\mylig.json

</pre>
Create a Logical Interconnect Group by using a JSON formatted input file.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

New-HPOVLogicalInterconnectGroup

#### SYNOPSIS

Create new Logical Interconnect Group.

#### SYNTAX

<pre><code> New-HPOVLogicalInterconnectGroup [-Name] &lt;String&gt; [-Bays] &lt;Hashtable&gt; [[-enableIgmpSnooping] &lt;Boolean&gt;] [[-igmpIdleTimeoutInterval] &lt;Int32&gt;] [[-enableFastMacCacheFailover] &lt;Boolean&gt;] [[-macRefreshInterval] &lt;Int32&gt;] [[-enableNetworkLoopProtection] &lt;Boolean&gt;] [[-enablePauseFloodProtection] &lt;Boolean&gt;] [[-SNMP] &lt;Hashtable&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVLogicalInterconnectGroup [-Import] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet provides the ability to create a Logical Interconnect Group.  Bays 1 and 2 are required, and need to be identical.

#### PARAMETERS


`-Name <String>`

	Required. The Logical Interconnect Group Name 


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


`-Bays <Hashtable>`

	Required. A [System.Collections.Hashtable] value of each Interconnect Bay.  Accepted values are: 

  
 * FlexFabric - HP VC FlexFabric 10Gb/24-Port Module 
 * Flex10 - HP VC Flex-10 Enet Module 
 * Flex1010D  - HP VC Flex-10/10D Module 
 * Flex2040f8 - HP VC FlexFabric-20/40 F8 Module 
 * VCFC20 - HP VC 8Gb 20-Port FC Module 
 * VCFC24 - HP VC 8Gb 24-Port FC Module 
 * FEX- Cisco Fabric Extender for HP BladeSystem 
 		 
 E.g. @{1 = "Flex10";2 = "Flex10";3 = "FlexFabric";4 = "Flexfabric";5 = "";6 = "";7 = "";8 = "";} 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-enableIgmpSnooping [<Boolean>]`

	Optional. The IGMP snooping feature allows interconnects to monitor the IGMP IP multicast membership activities and configure hardware Layer 2 switching behavior of multicast traffic to optimize network resource usage. Currently, only IGMP v1 and v2 (RFC 2236) are supported. 

 		 
 Default value: Disabled 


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
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-igmpIdleTimeoutInterval [<Int32>]`

	Optional. The Group Membership Interval value, as specified by the IGMP v2 specification (RFC 2236). 

 For optimum network resource usage, set the timeout interval to match your network's multicast router settings. 
 		 
 Data type:  Numeric; unit of measure is seconds 
 Default value:  260 
 Required: Yes, if IGMP snooping is enabled 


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
<td>260 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-enableFastMacCacheFailover [<Boolean>]`

	Optional. When an uplink that was in standby mode becomes active, it can take several minutes for external Ethernet interconnects to recognize that the server blades can now be reached on this newly active connection. 

 Enabling Fast MAC Cache Failover causes Ethernet packets to be transmitted on the newly active connection, which enables the external Ethernet interconnects to identify the new connection (and update their MAC caches). 
 The transmission sequence is repeated a few times at the MAC refresh interval and completes in about 1 minute. 
  
 Default value:  Enabled 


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
<td>True </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-macRefreshInterval [<Int32>]`

	Optional. The time interval at which MAC caches are refreshed 

 		 
 Data type:  Numeric; unit of measure is seconds 
 Default value: 5 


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
<td>5 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-enableNetworkLoopProtection [<Boolean>]`

	Aliases [-LoopProtect] 

 Optional. Enables or disables network loop protection. 
  
 Network loop protection: 
  
 The loop protection feature enables detection of loops on downlink ports, which can be Flex-10 logical ports or physical ports. The feature applies when Device Control Channel (DCC) protocol is running on the Flex-10 port. If DCC is not available, the feature applies to the physical downlink port. 
  
 Network loop protection uses two methods to detect loops: 
  
 1. It periodically injects a special probe frame into the VC domain and monitors downlink ports for the looped back probe frame. If this special probe frame is detected on downlink ports, the port is considered to cause the loop condition. 
  
 2. It monitors and intercepts common loop detection frames used in other switches. In network environments where the upstream switches send loop detection frames, the VC interconnects must ensure that any downlink loops do not cause these frames to be sent back to the uplink ports. Even though the probe frames ensure loops are detected, there is a small time window depending on the probe frame transmission interval in which the loop detection frames from the external switch might loop through down link ports and reach uplink ports. By intercepting the external loop detection frames on downlinks, the possibility of triggering loop protection on the upstream switch is eliminated. When network loop protection is enabled, VC interconnects intercept loop detection frames from various switch vendors, such as Cisco and HP Networking. 
  
 When the network loop protection feature is enabled, any probe frame or other supported loop detection frame received on a downlink port is considered to be causing the network loop, and the port is disabled immediately until an administrative action is taken. The administrative action involves resolving the loop condition and clearing the loop protection error condition. The loop detected status on a port can be cleared by un-assigning all networks from the profile connect corresponding to the port in the loop detected state. 
  
 The SNMP agent supports trap generation when a loop condition is detected or cleared. 
  
 Default value: Enabled 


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
<td>7</td></tr>
<tr>
<td>Default value</td>
<td>True </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-enablePauseFloodProtection [<Boolean>]`

	Aliases [-PauseProtect] 

 Optional. Enables or disables pause flood protection. 
  
 Pause flood protection: 
  
 Ethernet switch interfaces use pause frame based flow control mechanisms to control data flow. When a pause frame is received on a flow control enabled interface, the transmit operation is stopped for the pause duration specified in the pause frame. All other frames destined for this interface are queued up. If another pause frame is received before the previous pause timer expires, the pause timer is refreshed to the new pause duration value. If a steady stream of pause frames is received for extended periods of time, the transmit queue for that interface continues to grow until all queuing resources are exhausted. This condition severely impacts the switch operation on other interfaces. In addition, all protocol operations on the switch are impacted because of the inability to transmit protocol frames. Both port pause and priority-based pause frames can cause the same resource exhaustion condition. 
  
 VC interconnects provide the ability to monitor server downlink ports for pause flood conditions and take protective action by disabling the port. The default polling interval is 10 seconds and is not customer configurable. The SNMP agent supports trap generation when a pause flood condition is detected or cleared. 
  
 This feature operates at the physical port level. When a pause flood condition is detected on a Flex-10 physical port, all Flex-10 logical ports associated with physical ports are disabled. When the pause flood protection feature is enabled, this feature detects pause flood conditions on server downlink ports and disables the port. The port remains disabled until an administrative action is taken. The administrative action involves the following steps: 
  
 1. Resolve the issue with the NIC on the server causing the continuous pause generation. This might include updating the NIC firmware and device drivers. 
  
 Rebooting the server might not clear the pause flood condition if the cause of the pause flood condition is in the NIC firmware. In this case, the server must be completely disconnected from the power source to reset the NIC firmware. 
  
 2. Re-enable the disabled ports on the VC interconnect modules. 
  
 Default value: Enabled 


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
<td>8</td></tr>
<tr>
<td>Default value</td>
<td>True </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-SNMP [<Hashtable>]`

	Optional. SNMP Settings in a nested hashtable format. 

 		 
 Accepted properties (Property names and values are CasEsEnsitVE) 
 		 
 readCommunity <String> 
 Enabled <Bool> 
 systemContact <String> 
 snmpAccess <Array> (value: array of IP's with subnet mask bit or subnet address; e.g. for host: 192.168.1.1/32, Subnet 192.168.1.0/24) 
 trapDestinations <Array> 
 	|- trapDestination <String> (value: IP or FQDN of host) 
 	|- communityString <String> 
 	|- trapFormat <String> (value: "SNMPv1" or "SNMPv2") 
 	|- trapSeverities <Array> (filter values: "Critical", "Major", "Minor", "Warning", "Normal", "Info", "Unknown") 
 	|- enetTrapCategories <Array> (filter values: "PortStatus", "PortThresolds", "Other") 
 	|- fcTrapCategories <Array> (filter values: "PortStatus", "Other") 
 	|- vcmTrapCategories <Array> (filter values: "Legacy") 
 		 
 E.g. $SNMP = @{readCommunity = "MyTr@p1"; enabled=$True; systemContact = "Network Admin"; snmpAccess = @("192.168.1.2/32","10.1.1.0/24");trapDestinations = @(@{trapDestination="myhost.local";communityString="MyTr@p2";trapFormat="snmpv1";trapSeverities=@("critical", "major", "minor", "warning", "normal", "info", "unknown");fcTrapCategories=@("PortStatus", "Other")},@{trapDestination="192.168.1.10";communityString="N3tw0rkTrap";trapFormat="snmpv1";trapSeverities=@("critical", "major", "minor", "warning", "normal", "info", "unknown");fcTrapCategories=@("Port status", "Other")})} 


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
<td>9</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Import <Object>`

	Specify JSON source file to create Logical Interconnect Group. 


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
_**System.Collections.Hashtable**_
 <p> Hashtable containing Interconnect Bay layout and associated interconnect module.
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Logical Interconnect Group creation async task
 <p>
#### RELATED LINKS

* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnectGroup) 
* [Remove-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLogicalInterconnectGroup) 
* [New-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVEnclosureGroup)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $SNMP = @{readCommunity = "MyTr@p1"; enabled=$True; systemContact = "Network Admin"; snmpAccess = @("192.168.1.2/32","10.1.1.0/24");trapDestinations = @(@{trapDestination="myhost.local";communityString="MyTr@p2";trapFormat="snmpv1";trapSeverities=@("critical", "major", "minor", "warning", "normal", "info", "unknown");fcTrapCategories=@("PortStatus", "Other")})}
PS C:\> $Bays = @{1 = "FlexFabric";2 = "FlexFabric"}
PS C:\> New-HPOVLogicalInterconnectGroup "FlexFabric Production 1" -bays $Bays -snmp $SNMP


</pre>
Create a Logical Interconnect Group with VC FlexFabric modules in Bays 1 and 2, and SNMP Settings
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> New-HPOVLogicalInterconnectGroup -LIGName "Flex10/10D and FlexFabric Production 1" -bays @{1 = "Flex1010D";2 = "Flex1010D";3 = "FlexFabric";4 = "FlexFabric"} -enableIgmpSnooping $True -igmpIdleTimeoutInterval 300 -LoopProtect $True

</pre>
Create a Logical Interconnect Group with VC Flex10/10D in Bays 1 and 2, FlexFabric modules in Bays 3 and 4, Enable IGMP Snooping, IGMP Idle timeout and LoopProtect
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> New-HPOVLogicalInterconnectGroup -import c:\dir\mylig.json

</pre>
Create a Logical Interconnect Group by using a JSON formatted input file.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

New-HPOVLogicalInterconnectGroup

#### SYNOPSIS

Create new Logical Interconnect Group.

#### SYNTAX

<pre><code> New-HPOVLogicalInterconnectGroup [-Name] &lt;String&gt; [-Bays] &lt;Hashtable&gt; [[-enableIgmpSnooping] &lt;Boolean&gt;] [[-igmpIdleTimeoutInterval] &lt;Int32&gt;] [[-enableFastMacCacheFailover] &lt;Boolean&gt;] [[-macRefreshInterval] &lt;Int32&gt;] [[-enableNetworkLoopProtection] &lt;Boolean&gt;] [[-enablePauseFloodProtection] &lt;Boolean&gt;] [[-SNMP] &lt;Hashtable&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVLogicalInterconnectGroup [-Import] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet provides the ability to create a Logical Interconnect Group.  Bays 1 and 2 are required, and need to be identical.

#### PARAMETERS


`-Name <String>`

	Required. The Logical Interconnect Group Name 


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


`-Bays <Hashtable>`

	Required. A [System.Collections.Hashtable] value of each Interconnect Bay.  Accepted values are: 

  
 * FlexFabric - HP VC FlexFabric 10Gb/24-Port Module 
 * Flex10 - HP VC Flex-10 Enet Module 
 * Flex1010D  - HP VC Flex-10/10D Module 
 * Flex2040f8 - HP VC FlexFabric-20/40 F8 Module 
 * VCFC20 - HP VC 8Gb 20-Port FC Module 
 * VCFC24 - HP VC 8Gb 24-Port FC Module 
 * FEX- Cisco Fabric Extender for HP BladeSystem 
 		 
 E.g. @{1 = "Flex10";2 = "Flex10";3 = "FlexFabric";4 = "Flexfabric";5 = "";6 = "";7 = "";8 = "";} 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-enableIgmpSnooping [<Boolean>]`

	Optional. The IGMP snooping feature allows interconnects to monitor the IGMP IP multicast membership activities and configure hardware Layer 2 switching behavior of multicast traffic to optimize network resource usage. Currently, only IGMP v1 and v2 (RFC 2236) are supported. 

 		 
 Default value: Disabled 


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
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-igmpIdleTimeoutInterval [<Int32>]`

	Optional. The Group Membership Interval value, as specified by the IGMP v2 specification (RFC 2236). 

  
 For optimum network resource usage, set the timeout interval to match your network's multicast router settings. 
 		 
 Data type:  Numeric; unit of measure is seconds 
  
 Default value:  260 
  
 Required: Yes, if IGMP snooping is enabled 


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
<td>260 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-enableFastMacCacheFailover [<Boolean>]`

	Optional. When an uplink that was in standby mode becomes active, it can take several minutes for external Ethernet interconnects to recognize that the server blades can now be reached on this newly active connection. 

  
 Enabling Fast MAC Cache Failover causes Ethernet packets to be transmitted on the newly active connection, which enables the external Ethernet interconnects to identify the new connection (and update their MAC caches). 
  
 The transmission sequence is repeated a few times at the MAC refresh interval and completes in about 1 minute. 
  
 Default value:  Enabled 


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
<td>True </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-macRefreshInterval [<Int32>]`

	Optional. The time interval at which MAC caches are refreshed 

 		 
 Data type:  Numeric; unit of measure is seconds 
  
 Default value: 5 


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
<td>5 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-enableNetworkLoopProtection [<Boolean>]`

	Aliases [-LoopProtect] 

 Optional. Enables or disables network loop protection. 
  
 Network loop protection: 
  
 The loop protection feature enables detection of loops on downlink ports, which can be Flex-10 logical ports or physical ports. The feature applies when Device Control Channel (DCC) protocol is running on the Flex-10 port. If DCC is not available, the feature applies to the physical downlink port. 
  
 Network loop protection uses two methods to detect loops: 
  
 1. It periodically injects a special probe frame into the VC domain and monitors downlink ports for the looped back probe frame. If this special probe frame is detected on downlink ports, the port is considered to cause the loop condition. 
  
 2. It monitors and intercepts common loop detection frames used in other switches. In network environments where the upstream switches send loop detection frames, the VC interconnects must ensure that any downlink loops do not cause these frames to be sent back to the uplink ports. Even though the probe frames ensure loops are detected, there is a small time window depending on the probe frame transmission interval in which the loop detection frames from the external switch might loop through down link ports and reach uplink ports. By intercepting the external loop detection frames on downlinks, the possibility of triggering loop protection on the upstream switch is eliminated. When network loop protection is enabled, VC interconnects intercept loop detection frames from various switch vendors, such as Cisco and HP Networking. 
  
 When the network loop protection feature is enabled, any probe frame or other supported loop detection frame received on a downlink port is considered to be causing the network loop, and the port is disabled immediately until an administrative action is taken. The administrative action involves resolving the loop condition and clearing the loop protection error condition. The loop detected status on a port can be cleared by un-assigning all networks from the profile connect corresponding to the port in the loop detected state. 
  
 The SNMP agent supports trap generation when a loop condition is detected or cleared. 
  
 Default value: Enabled 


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
<td>7</td></tr>
<tr>
<td>Default value</td>
<td>True </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-enablePauseFloodProtection [<Boolean>]`

	Aliases [-PauseProtect] 

 Optional. Enables or disables pause flood protection. 
  
 Pause flood protection: 
  
 Ethernet switch interfaces use pause frame based flow control mechanisms to control data flow. When a pause frame is received on a flow control enabled interface, the transmit operation is stopped for the pause duration specified in the pause frame. All other frames destined for this interface are queued up. If another pause frame is received before the previous pause timer expires, the pause timer is refreshed to the new pause duration value. If a steady stream of pause frames is received for extended periods of time, the transmit queue for that interface continues to grow until all queuing resources are exhausted. This condition severely impacts the switch operation on other interfaces. In addition, all protocol operations on the switch are impacted because of the inability to transmit protocol frames. Both port pause and priority-based pause frames can cause the same resource exhaustion condition. 
  
 VC interconnects provide the ability to monitor server downlink ports for pause flood conditions and take protective action by disabling the port. The default polling interval is 10 seconds and is not customer configurable. The SNMP agent supports trap generation when a pause flood condition is detected or cleared. 
  
 This feature operates at the physical port level. When a pause flood condition is detected on a Flex-10 physical port, all Flex-10 logical ports associated with physical ports are disabled. When the pause flood protection feature is enabled, this feature detects pause flood conditions on server downlink ports and disables the port. The port remains disabled until an administrative action is taken. The administrative action involves the following steps: 
  
 1. Resolve the issue with the NIC on the server causing the continuous pause generation. This might include updating the NIC firmware and device drivers. 
  
 Rebooting the server might not clear the pause flood condition if the cause of the pause flood condition is in the NIC firmware. In this case, the server must be completely disconnected from the power source to reset the NIC firmware. 
  
 2. Re-enable the disabled ports on the VC interconnect modules. 
  
 Default value: Enabled 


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
<td>8</td></tr>
<tr>
<td>Default value</td>
<td>True </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-SNMP [<Hashtable>]`

	Optional. SNMP Settings in a nested hashtable format. 

 		 
 Accepted properties (Property names and values are CasEsEnsitVE) 
 		 
 readCommunity <String> 
 Enabled <Bool> 
 systemContact <String> 
 snmpAccess <Array> (value: array of IP's with subnet mask bit or subnet address; e.g. for host: 192.168.1.1/32, Subnet 192.168.1.0/24) 
 trapDestinations <Array> 
 	|- trapDestination <String> (value: IP or FQDN of host) 
 	|- communityString <String> 
 	|- trapFormat <String> (value: "SNMPv1" or "SNMPv2") 
 	|- trapSeverities <Array> (filter values: "Critical", "Major", "Minor", "Warning", "Normal", "Info", "Unknown") 
 	|- enetTrapCategories <Array> (filter values: "PortStatus", "PortThresolds", "Other") 
 	|- fcTrapCategories <Array> (filter values: "PortStatus", "Other") 
 	|- vcmTrapCategories <Array> (filter values: "Legacy") 
 		 
 E.g. $SNMP = @{readCommunity = "MyTr@p1"; enabled=$True; systemContact = "Network Admin"; snmpAccess = @("192.168.1.2/32","10.1.1.0/24");trapDestinations = @(@{trapDestination="myhost.local";communityString="MyTr@p2";trapFormat="snmpv1";trapSeverities=@("critical", "major", "minor", "warning", "normal", "info", "unknown");fcTrapCategories=@("PortStatus", "Other")},@{trapDestination="192.168.1.10";communityString="N3tw0rkTrap";trapFormat="snmpv1";trapSeverities=@("critical", "major", "minor", "warning", "normal", "info", "unknown");fcTrapCategories=@("Port status", "Other")})} 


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
<td>9</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Import <Object>`

	Import JSON file to create LIG. 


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
_**System.Collections.Hashtable**_
 <p> Hashtable containing Interconnect Bay layout and associated interconnect module.
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Logical Interconnect Group creation async task
 <p>
#### RELATED LINKS

* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnectGroup) 
* [Remove-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLogicalInterconnectGroup) 
* [New-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVEnclosureGroup)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $SNMP = @{readCommunity = "MyTr@p1"; enabled=$True; systemContact = "Network Admin"; snmpAccess = @("192.168.1.2/32","10.1.1.0/24");trapDestinations = @(@{trapDestination="myhost.local";communityString="MyTr@p2";trapFormat="snmpv1";trapSeverities=@("critical", "major", "minor", "warning", "normal", "info", "unknown");fcTrapCategories=@("PortStatus", "Other")})}
PS C:\> $Bays = @{1 = "FlexFabric";2 = "FlexFabric"}
PS C:\> New-HPOVLogicalInterconnectGroup "FlexFabric Production 1" -bays $Bays -snmp $SNMP


</pre>
Create a Logical Interconnect Group with VC FlexFabric modules in Bays 1 and 2, and SNMP Settings
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> New-HPOVLogicalInterconnectGroup -LIGName "Flex10/10D and FlexFabric Production 1" -bays @{1 = "Flex1010D";2 = "Flex1010D";3 = "FlexFabric";4 = "FlexFabric"} -enableIgmpSnooping $True -igmpIdleTimeoutInterval 300 -LoopProtect $True

</pre>
Create a Logical Interconnect Group with VC Flex10/10D in Bays 1 and 2, FlexFabric modules in Bays 3 and 4, Enable IGMP Snooping, IGMP Idle timeout and LoopProtect
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> New-HPOVLogicalInterconnectGroup -import c:\dir\mylig.json

</pre>
Create a Logical Interconnect Group by using a JSON formatted input file.

            
            

***
<div align=right><a href="#Top">Top</a></div>



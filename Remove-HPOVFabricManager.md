<a name="top"></a>
 <h4><a href="#4.10">Library Version 4.10</a></h4>
 <a name="4.10"></a>

### <u>HPE OneView 4.10 Library</u>

## Remove-HPOVFabricManager
<p>


### SYNTAX
<p>
<pre><code>Remove-HPOVFabricManager [-InputObject] &lt;HPOneView.Networking.FabricManager[]&gt;[ [-Force] &lt;SwitchParameter&gt;][ [-ApplianceConnection] &lt;Array&gt;][ [-WhatIf] &lt;SwitchParameter&gt;][ [-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Fabric Managers is a resource manager in HPE OneView that enables integration of a Cisco ACI fabric (an external entity) with HPE Synergy. A fabric manager aligns HPE OneView resources as defined by Cisco Application Policy Infrastructure Controller (APIC) policies. It represents a remote Cisco APIC or an APIC cluster that manages a Cisco ACI fabric.

You can operate a fabric manager after adding it in HPE OneView and configure a list of tenants to cover policies necessary for HPE Synergy and Cisco APIC integration.

Remediation of networks, network sets, and logical interconnects 
Remediation is a process to convert a noncompliant health state of an HPE OneView resource to a compliant health state with respect to APIC policy definitions.

The following conditions cause the fabric manager to be unable to synchronize with network policies:

	*  One or more networks connected across uplink sets in a logical interconnect within HPE Synergy have the same VLAN tag
	*  The two networks are shared across tenants 

When a fabric manager is non compliant with APIC network policies, a software remediation enables a fabric manager to synchronize with network policies. A compliance report is generated immediately after adding a fabric manager and is updated again after remediation. The compliance report details actions that you can perform to remediate inconsistencies. There are indicators for compliant, noncompliant, and compliance-check progress for each resource. Every tenant has a list of consistent and inconsistent reports based on the compliance records generated for a tenant. An inconsistency appears in the form of an alert, which contains an action choice: auto-remediate or manual. If you choose to auto-remediate, an automatic update of the selected HPE OneView resource will initiate.


### Parameters

-ApplianceConnection &lt;Array&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Confirm &lt;SwitchParameter&gt;<p>


<table><tbody><tr><td>Aliases</td><td>cf</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Force &lt;SwitchParameter&gt;<p>
Force delete the resource.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -InputObject &lt;HPOneView.Networking.FabricManager[]&gt;<p>
The HPOneView.Networking.FabricManager resource to remove.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -WhatIf &lt;SwitchParameter&gt;<p>


<table><tbody><tr><td>Aliases</td><td>wi</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**HPOneView.Networking.FabricManager**_

 The fabric manager resource from Get-HPOVFabricManager.



### Return Values

_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_

 

Async task Resource object for configuring port monitoring on the requested logical intercinnect.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Get-HPOVFabricManager -Name fabricmgr.domain.com -ErrorAction Stop | Remove-HPOVFabricManager
</pre>
Remove the specified fabric manager.



### Related Links

* [Get-HPOVInterconnect](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVInterconnect)
* [Get-HPOVInterconnectType](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVInterconnectType)
* [Get-HPOVLogicalInterconnect](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnect)
* [Get-HPOVSasLogicalInterconnect](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSasLogicalInterconnect)
* [Get-HPOVLogicalInterconnectGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnectGroup)
* [Get-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)
* [Get-HPOVNetworkSet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetworkSet)
* [Get-HPOVSasInterconnectType](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSasInterconnectType)
* [Get-HPOVUplinkSet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVUplinkSet)
* [Install-HPOVLogicalInterconnectFirmware](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Install-HPOVLogicalInterconnectFirmware)
* [New-HPOVLogicalInterconnectGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLogicalInterconnectGroup)
* [New-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetwork)
* [New-HPOVNetworkSet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetworkSet)
* [New-HPOVQosConfig](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVQosConfig)
* [New-HPOVQosTrafficClass](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVQosTrafficClass)
* [New-HPOVSnmpConfiguration](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVSnmpConfiguration)
* [New-HPOVSnmpTrapDestination](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVSnmpTrapDestination)
* [New-HPOVUplinkSet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVUplinkSet)
* [Remove-HPOVLogicalInterconnectGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLogicalInterconnectGroup)
* [Remove-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVNetwork)
* [Remove-HPOVNetworkSet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVNetworkSet)
* [Set-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVNetwork)
* [Set-HPOVNetworkSet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVNetworkSet)
* [Show-HPOVLogicalInterconnectMacTable](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVLogicalInterconnectMacTable)
* [Show-HPOVPortStatistics](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVPortStatistics)
* [Update-HPOVLogicalInterconnect](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVLogicalInterconnect)
* [Get-HPOVSwitchType](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSwitchType)
* [Get-HPOVLogicalSwitch](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalSwitch)
* [New-HPOVLogicalSwitch](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLogicalSwitch)
* [Update-HPOVLogicalSwitch](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVLogicalSwitch)
* [Remove-HPOVLogicalSwitch](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLogicalSwitch)
* [Get-HPOVLogicalSwitchGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalSwitchGroup)
* [New-HPOVLogicalSwitchGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLogicalSwitchGroup)
* [Remove-HPOVLogicalSwitchGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLogicalSwitchGroup)
* [Get-HPOVSwitch](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSwitch)
* [New-HPOVSnmpV3User](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVSnmpV3User)
* [Disable-HPOVLogicalInterconnectPortMonitoring](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Disable-HPOVLogicalInterconnectPortMonitoring)
* [Enable-HPOVLogicalInterconnectPortMonitoring](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Enable-HPOVLogicalInterconnectPortMonitoring)
* [Get-HPOVLogicalInterconnectPortMonitoring](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnectPortMonitoring)
* [Add-HPOVFabricManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVFabricManager)
* [Get-HPOVFabricManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVFabricManager)


***
<div align=right><a href="#Top">Top</a></div>

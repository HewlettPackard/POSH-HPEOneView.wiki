<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

New-HPOVUplinkSet

#### SYNOPSIS

Create a new Uplink Set in a Logical Interconnect Group.

#### SYNTAX
<pre><code>
New-HPOVUplinkSet [-ligName] &lt;String&gt; [-Name] &lt;String&gt; [-Type] &lt;String&gt; [[-Networks] &lt;Array&gt;] [[-nativeEthNetwork] &lt;String&gt;] [[-UplinkPorts] &lt;Array&gt;] [[-EthMode] &lt;String&gt;] [[-lacpTimer] &lt;String&gt;] [[-fcUplinkSpeed] &lt;String&gt;] [&lt;CommonParameters&gt;]
</code></pre>

#### DESCRIPTION
Create a new Uplink Set in a Logical Interconnect Group. The Logical Interconnect Group must already exist.  Multiple networks and multiple uplink ports can be assigned to the uplink set during creation.

#### PARAMETERS
`-ligName <String>`

Logical Interconnect Group Name to create the Uplink set for. 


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

 `-Name <String>`

Aliases [-usName] 

 Logical Uplink set Name 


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
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-Type <String>`

Aliases [-usType] 

 Uplink set Type.  Accepted values are  
  
 * Ethernet (Default) 
 * FibreChannel 
 * Tunnel 
 * Untagged 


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

 `-Networks [<Array>]`

Aliases [-usNetworks] 

 Array of Ethernet Network Names 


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

 `-nativeEthNetwork [<String>]`

Aliases [-usNativeEthNetwork, -Native, -PVID] 

 The valid name of the Native Ethernet Network that is a member of the usNetworks parameter. 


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

 `-UplinkPorts [<Array>]`

Aliases [-usUplinkPorts] 

 Array of uplink ports with "BAYID:FacePlatePortID".   
  
 FlexFabric e.g. @("BAY1:X1","BAY1:X2") or "BAY1:X5","BAY2:X5" 
 VC Fibre Channel e.g. @("BAY3:1","BAY3:2") or "BAY3:1","BAY3:2" 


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
<td>@() </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-EthMode [<String>]`

Aliases [-usEthMode] 

 Sets the LACP mode on the uplink ports. Valid for ETHERNET Uplinks only. Acceopted Values: 
  
 * Auto (Default) 
 * Failover 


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
<td>Auto </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-lacpTimer [<String>]`

Set the LACP Timer value, which sets the lacpdu frequecy to the LACP peer.  Accepted values: 

  
 * Long (Default) 
 * Short 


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
<td>Long </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-fcUplinkSpeed [<String>]`

Specify the Fibre Channel Uplink Port speed.  Accepted values: 

  
 * Auto (Default) 
 * 2 
 * 4 
 * 8 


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
<td>Auto </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_None. You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

    Async Task Resource object.

    

#### RELATED LINKS

* [New-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLogicalInterconnectGroup) 
* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLogicalInterconnectGroup) 
* [Get-HPOVLogicalInterconnect] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLogicalInterconnect) 
* [Get-HPOVUplinkSet] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVUplinkSet)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> New-HPOVUplinkSet -ligName "LIG Prod" -Name "US1" -Type "Ethernet" -Networks "RED,BLUE,GREEN" -NativeEthNetwork "RED" -UplinkPorts "BAY1:X5","BAY1:X6","BAY2:X5","BAY2:X6", -EthMode "Auto"

</pre></code>
To Create an Ethernet Uplink Template
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> New-HPOVUplinkSet -ligName "LIG Prod" -Name "Fabric A" -Type "FibreChannel" -Networks "FABRIC_A" -UplinkPorts "BAY1:X1","BAY1:X2"

</pre></code>
To Create a Fibre Channel Uplink Template for VC FlexFabric modules.
 
<pre><code>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> New-HPOVUplinkSet -ligName "LIG Prod" -Name "VCFC Fabric A" -Type "FibreChannel" -Networks "VCFC FABRIC A" -UplinkPorts "BAY3:1","BAY3:2"

</pre></code>
To Create a Fibre Channel Uplink Template for VC Fibre Channel modules.

            
            
***
<div align=right><a href="#Top">Top</a></div>


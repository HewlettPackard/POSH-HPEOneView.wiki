<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

New-HPOVUplinkSet

#### SYNOPSIS

Create a new Uplink Set in a Logical Interconnect Group.

#### SYNTAX

<pre><code> New-HPOVUplinkSet [[-Resource] &lt;Object&gt;] [-Name] &lt;String&gt; [-Type] &lt;String&gt; [[-Networks] &lt;Array&gt;] [[-NativeEthNetwork] &lt;Object&gt;] [[-UplinkPorts] &lt;Array&gt;] [[-EthMode] &lt;String&gt;] [[-lacpTimer] &lt;String&gt;] [[-PrimaryPort] &lt;String&gt;] [[-fcUplinkSpeed] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVUplinkSet [[-Resource] &lt;Object&gt;] [-Name] &lt;String&gt; [-Type] &lt;String&gt; [[-Networks] &lt;Array&gt;] [[-UplinkPorts] &lt;Array&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Create a new Uplink Set in a Logical Interconnect Group. The Logical Interconnect Group must already exist.  Multiple networks and multiple uplink ports can be assigned to the uplink set during creation.

#### PARAMETERS


`-Resource [<Object>]`

	Aliases [-li, -lig] 

 Either a Logical Interconnect Group (Get-HPOVLogicalInterconnectGroup) or Logical Interconnect (Get-HPOVLogicalInterconnect) resource object. 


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


`-NativeEthNetwork [<Object>]`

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

 Sets the LACP mode on the uplink ports. Valid for ETHERNET Uplinks only. Accepted Values: 
  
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
<td>Short </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-PrimaryPort [<String>]`

	Specify the Primary Uplink Port when EthMode is set to Failover.  Parameter is not valid when EthMode parameter is set to Auto. 

  
 Example: 'Bay1:X1' 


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
<td>10</td></tr>
<tr>
<td>Default value</td>
<td>Auto </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ApplianceConnection [<Object>]`

	Aliases [-Appliance] 

  
 Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used. 
  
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
<td>true (ByPropertyName)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**HPOneView.Networking.LogicalInterconnect [System.Management.Automation.PSCustomObject]**_
 <p> Logical Interconnect Resource from Get-HPOVLogicalInterconnect
 <p> _**HPOneView.Networking.LogicalInterconnectGroup [System.Management.Automation.PSCustomObject]**_
 <p> Logical Interconnect Group Resource from Get-HPOVLogicalInterconnectGroup
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async Task Resource object.
 <p>
#### RELATED LINKS

* [New-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLogicalInterconnectGroup) 
* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnectGroup) 
* [Get-HPOVLogicalInterconnect] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnect) 
* [Get-HPOVUplinkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVUplinkSet)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVLogicalInterconnectGroup 'LIG Prod' | New-HPOVUplinkSet -Name "Uplink Set 1" -Type Ethernet -Networks "RED","BLUE","GREEN" -NativeEthNetwork "RED" -UplinkPorts "BAY1:X5","BAY1:X6","BAY2:X5","BAY2:X6" -EthMode "Auto"

</pre>
To Create an Ethernet Uplink Template
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $ethNets = 'Net1','Net2','Net3' | Get-HPOVNetwork -Type Ethernet
PS C:\> Get-HPOVLogicalInterconnectGroup 'LIG Prod' | New-HPOVUplinkSet -Name "Uplink Set 1" -Type Ethernet -Networks $ethNets -NativeEthNetwork $ethNets[0] -UplinkPorts "BAY1:X5","BAY1:X6","BAY2:X5","BAY2:X6" -EthMode "Auto"


</pre>
Get the network resource objects, and define a new Uplink Set template that will be assigned to the Logical Interconnect Group resource.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $LIGProd = Get-HPOVLogicalInterconnectGroup 'LIG Prod'
PS C:\> New-HPOVUplinkSet -Resource $LIGProd -Name "Fabric A" -Type FibreChannel -Networks "FABRIC_A" -UplinkPorts "BAY1:X1","BAY1:X2"


</pre>
To Create a Fibre Channel Uplink Template for VC FlexFabric modules.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVLogicalInterconnect 'Encl1 LIG Prod' | New-HPOVUplinkSet -Name "New Uplink Set" -Type Ethernet -Networks "RED","BLUE","GREEN" -NativeEthNetwork "RED" -UplinkPorts "BAY1:X5","BAY1:X6","BAY2:X5","BAY2:X6" -EthMode "Auto"

</pre>
Add a new Uplink Set to an existing Logical Interconnect resource.
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> $LI = Get-HPOVLogicalInterconnect 'Encl1 LIG Prod'

</pre>
PS C:\> New-HPOVUplinkSet -Resource $LI -Name "Fabric A" -Type FibreChannel -Networks FABRIC_A -UplinkPorts "BAY1:X1","BAY1:X2"

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

New-HPOVUplinkSet

#### SYNOPSIS

Create a new Uplink Set in a Logical Interconnect Group.

#### SYNTAX

<pre><code> New-HPOVUplinkSet [-ligName] &lt;String&gt; [-Name] &lt;String&gt; [-Type] &lt;String&gt; [[-Networks] &lt;Array&gt;] [[-nativeEthNetwork] &lt;String&gt;] [[-UplinkPorts] &lt;Array&gt;] [[-EthMode] &lt;String&gt;] [[-lacpTimer] &lt;String&gt;] [[-fcUplinkSpeed] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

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
_**None. You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Async Task Resource object.
 <p>
#### RELATED LINKS

* [New-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLogicalInterconnectGroup) 
* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnectGroup) 
* [Get-HPOVLogicalInterconnect] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnect) 
* [Get-HPOVUplinkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVUplinkSet)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> New-HPOVUplinkSet -ligName "LIG Prod" -Name "US1" -Type "Ethernet" -Networks "RED","BLUE","GREEN" -NativeEthNetwork "RED" -UplinkPorts "BAY1:X5","BAY1:X6","BAY2:X5","BAY2:X6" -EthMode "Auto"

</pre>
To Create an Ethernet Uplink Template
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> New-HPOVUplinkSet -ligName "LIG Prod" -Name "Fabric A" -Type "FibreChannel" -Networks "FABRIC_A" -UplinkPorts "BAY1:X1","BAY1:X2"

</pre>
To Create a Fibre Channel Uplink Template for VC FlexFabric modules.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> New-HPOVUplinkSet -ligName "LIG Prod" -Name "VCFC Fabric A" -Type "FibreChannel" -Networks "VCFC FABRIC A" -UplinkPorts "BAY3:1","BAY3:2"

</pre>
To Create a Fibre Channel Uplink Template for VC Fibre Channel modules.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

New-HPOVUplinkSet

#### SYNOPSIS

Create a new Uplink Set in a Logical Interconnect Group.

#### SYNTAX

<pre><code> New-HPOVUplinkSet [-ligName] &lt;String&gt; [-Name] &lt;String&gt; [-Type] &lt;String&gt; [[-Networks] &lt;Array&gt;] [[-nativeEthNetwork] &lt;String&gt;] [[-UplinkPorts] &lt;Array&gt;] [[-EthMode] &lt;String&gt;] [[-lacpTimer] &lt;String&gt;] [[-fcUplinkSpeed] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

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
_**None. You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Async Task Resource object.
 <p>
#### RELATED LINKS

* [New-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLogicalInterconnectGroup) 
* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnectGroup) 
* [Get-HPOVLogicalInterconnect] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnect) 
* [Get-HPOVUplinkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVUplinkSet)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> New-HPOVUplinkSet -ligName "LIG Prod" -Name "US1" -Type "Ethernet" -Networks "RED","BLUE","GREEN" -NativeEthNetwork "RED" -UplinkPorts "BAY1:X5","BAY1:X6","BAY2:X5","BAY2:X6" -EthMode "Auto"

</pre>
To Create an Ethernet Uplink Template
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> New-HPOVUplinkSet -ligName "LIG Prod" -Name "Fabric A" -Type "FibreChannel" -Networks "FABRIC_A" -UplinkPorts "BAY1:X1","BAY1:X2"

</pre>
To Create a Fibre Channel Uplink Template for VC FlexFabric modules.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> New-HPOVUplinkSet -ligName "LIG Prod" -Name "VCFC Fabric A" -Type "FibreChannel" -Networks "VCFC FABRIC A" -UplinkPorts "BAY3:1","BAY3:2"

</pre>
To Create a Fibre Channel Uplink Template for VC Fibre Channel modules.

            
            

***
<div align=right><a href="#Top">Top</a></div>



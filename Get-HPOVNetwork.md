<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVNetwork

#### SYNOPSIS

Retrieve Network resource(s).

#### SYNTAX

<pre><code> Get-HPOVNetwork [[-Name] &lt;String&gt;] [[-Type] &lt;String&gt;] [[-Purpose] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;] [[-exportFile] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain a collection of network resources which have the specified type and/or name.  The default connection information is included in the returned network resources.

#### PARAMETERS


`-Name [<String>]`

	The name of the network resource to be returned.  All network resources will be returned if omitted.  Supports '*' wildcard character. 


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


`-Type [<String>]`

	The type of the network resource to be returned.  Valid types are "Ethernet" for Ethernet networks, "FC" or "FibreChannel" for Fibre Channel networks.  All network resources will be returned if omitted. 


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


`-Purpose [<String>]`

	 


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


`-exportFile [<String>]`

	Aliases  [-x, -export] 

 The full path and file name to export the JSON formatted definition of the networks to a file. The directory for the file is validated prior to execution and the function returns an error is the directory does not exist. 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**System.String**_
 <p> Network Resource Name(s).
 <p>

#### OUTPUTS
_**HPOneView.Networking.EthernetNetwork [System.Management.Automation.PSCustomObject]**_
 <p> Single Ethernet Network resource.
 <p> _**HPOneView.Networking.FibreChannelNetwork [System.Management.Automation.PSCustomObject]**_
 <p> Single Fibre Channel Network resource.
 <p> _**HPOneView.Networking.FCoENetwork [System.Management.Automation.PSCustomObject]**_
 <p> Single FCoE Network resource.
 <p> _**System.Collections.ArrayList**_
 <p> Multiple Network Object resources
 <p>
#### RELATED LINKS

* [Set-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVNetwork) 
* [New-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetwork) 
* [Get-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetworkSet)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $net41 = Get-HPOVNetwork -name "Net-41"

</pre>
Return the network resource with the name "Net-41"
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $ethNets = Get-HPOVNetwork -type Ethernet

</pre>
Return all the Ethernet network resources
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $ethNets = Get-HPOVNetwork VLAN_19*

</pre>
Return all Ethernet Networks that match 'VLAN_19*'.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> $ethNets = 'Net1','Net2','Net3' | Get-HPOVNetwork -Type Ethernet

</pre>
Return Net1, Net2, and Net3 Ethernet Networks from the specified appliance connection.
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> Get-HPOVNetwork -exportFile "c:\myApplianceConfig\myNets.json"

</pre>
Exports all networks to the file myNets.json in JSON format.
 
<pre>-------------------------- EXAMPLE 6 --------------------------
        
PS C:\> Get-HPOVNetwork -x "c:\myApplianceConfig\myNets.json" -type Ethernet

</pre>
Exports only the ethernet networks to the file myNets.json.
 
<pre>-------------------------- EXAMPLE 7 --------------------------
        
PS C:\> Get-HPOVNetwork
Type: Ethernet


Name       Type   VLAN ID Purpose     Smartlink Private Network Status Preferred Bandwidth Max Bandwidth
----       ----   ------- -------     --------- --------------- ------ ------------------- -------------
VLAN 1-A   Tagged 1       Management  True      False           OK     2500                10000
VLAN 1-B   Tagged 1       Management  True      False           OK     2500                10000
VLAN 10-A  Tagged 10      VMMigration True      False           OK     2500                10000
VLAN 10-B  Tagged 10      VMMigration True      False           OK     2500                10000
VLAN 101-A Tagged 101     General     True      False           OK     2500                10000
VLAN 101-B Tagged 101     General     True      False           OK     2500                10000
VLAN 102-A Tagged 102     General     True      False           OK     2500                10000
VLAN 102-B Tagged 102     General     True      False           OK     2500                10000
VLAN 103-A Tagged 103     General     True      False           OK     2500                10000
VLAN 103-B Tagged 103     General     True      False           OK     2500                10000
VLAN 104-A Tagged 104     General     True      False           OK     2500                10000
VLAN 104-B Tagged 104     General     True      False           OK     2500                10000
VLAN 105-A Tagged 105     General     True      False           OK     2500                10000
VLAN 105-B Tagged 105     General     True      False           OK     2500                10000
VLAN 20-A  Tagged 20      General     True      False           OK     2500                10000
VLAN 20-B  Tagged 20      General     True      False           OK     2500                10000
VLAN 201-A Tagged 201     General     True      False           OK     2500                10000
VLAN 201-B Tagged 201     General     True      False           OK     2500                10000
VLAN 30-A  Tagged 30      General     True      False           OK     2500                10000
VLAN 30-B  Tagged 30      General     True      False           OK     2500                10000
VLAN 301-A Tagged 301     General     True      False           OK     2500                10000
VLAN 301-B Tagged 301     General     True      False           OK     2500                10000
VLAN 40-A  Tagged 40      General     True      False           OK     2500                10000
VLAN 40-B  Tagged 40      General     True      False           OK     2500                10000
VLAN 401-A Tagged 401     General     True      False           OK     2500                10000
VLAN 401-B Tagged 401     General     True      False           OK     2500                10000
VLAN 50-A  Tagged 50      General     True      False           OK     2500                10000
VLAN 50-B  Tagged 50      General     True      False           OK     2500                10000
VLAN 501-A Tagged 501     General     True      False           OK     2500                10000
VLAN 501-B Tagged 501     General     True      False           OK     2500                10000


    Type: Fibre Channel


Name              Status Type         Typical Bandwidth Max Bandwidth Auto Login Redistribution Link Stability Interval
----              ------ ----         ----------------- ------------- ------------------------- -----------------------
3PAR SAN DA A     OK     DirectAttach 4000              8000          False                     0
3PAR SAN DA B     OK     DirectAttach 4000              8000          False                     0
3PAR SAN Fabric A OK     FabricAttach 4000              8000          True                      30
3PAR SAN Fabric B OK     FabricAttach 4000              8000          True                      30

	
    Type: FCoE


Name   Status vlanId Typical Bandwidth Max Bandwidth Associated SAN
----   ------ ------ ----------------- ------------- --------------
fcoe1  OK     134    2500              20000
FCOE3  OK     11     2500              10000
FCOE2  OK     10     2500              10000
FCOE12 OK     12     2500              10000


</pre>
Get all available networks.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVNetwork

#### SYNOPSIS

Retrieve Network resource(s).

#### SYNTAX

<pre><code> Get-HPOVNetwork [[-name] &lt;String&gt;] [[-type] &lt;String&gt;] [[-exportFile] &lt;String&gt;] [[-Report] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain a collection of network resources which have the specified type and/or name.  The default connection information is included in the returned network resources.

#### PARAMETERS


`-name [<String>]`

	The name of the network resource to be returned.  All network resources will be returned if omitted.  Supports '*' wildcard character. 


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


`-type [<String>]`

	The type of the network resource to be returned.  Valid types are "Ethernet" for Ethernet networks, "FC" or "FibreChannel" for Fibre Channel networks.  All network resources will be returned if omitted. 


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


`-exportFile [<String>]`

	Aliases  [-x, -export] 

 The full path and file name to export the JSON formatted definition of the networks to a file. The directory for the file is validated prior to execution and the function returns an error is the directory does not exist. 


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


`-Report [<SwitchParameter>]`

	Deprecated. Generate a report of the specific or all networks. 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**HPOneView.Networking.Networks.Ethernet [System.Management.Automation.PSCustomObject]**_
 <p> Single Ethernet Network resource.
 <p> _**HPOneView.Networking.Networks.FibreChannel [System.Management.Automation.PSCustomObject]**_
 <p> Single Fibre Channel Network resource.
 <p> _**System.Array**_
 <p> Multiple Network resources
 <p>
#### RELATED LINKS

* [Set-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVNetwork) 
* [New-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetwork) 
* [Get-HPOVNetworkSets] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetworkSets)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $net41 = Get-HPOVNetwork -name "Net-41"

</pre>
Return the network resource with the name "Net-41"
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $ethNets = Get-HPOVNetwork -type Ethernet

</pre>
Return all the Ethernet network resources
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $ethNets = Get-HPOVNetwork VLAN_19*

</pre>
Return all Ethernet Networks that match 'VLAN_19*'.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVNetwork -exportFile "c:\myApplianceConfig\myNets.json"

</pre>
Exports all networks to the file myNets.json in JSON format.
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> Get-HPOVNetwork -x "c:\myApplianceConfig\myNets.json" -type Ethernet

</pre>
Exports only the ethernet networks to the file myNets.json.
 
<pre>-------------------------- EXAMPLE 6 --------------------------
        
PS C:\> Get-HPOVNetwork
Type: Ethernet


Name       Type   VLAN ID Purpose     Smartlink Private Network Status Preferred Bandwidth Max Bandwidth
----       ----   ------- -------     --------- --------------- ------ ------------------- -------------
VLAN 1-A   Tagged 1       Management  True      False           OK     2500                10000
VLAN 1-B   Tagged 1       Management  True      False           OK     2500                10000
VLAN 10-A  Tagged 10      VMMigration True      False           OK     2500                10000
VLAN 10-B  Tagged 10      VMMigration True      False           OK     2500                10000
VLAN 101-A Tagged 101     General     True      False           OK     2500                10000
VLAN 101-B Tagged 101     General     True      False           OK     2500                10000
VLAN 102-A Tagged 102     General     True      False           OK     2500                10000
VLAN 102-B Tagged 102     General     True      False           OK     2500                10000
VLAN 103-A Tagged 103     General     True      False           OK     2500                10000
VLAN 103-B Tagged 103     General     True      False           OK     2500                10000
VLAN 104-A Tagged 104     General     True      False           OK     2500                10000
VLAN 104-B Tagged 104     General     True      False           OK     2500                10000
VLAN 105-A Tagged 105     General     True      False           OK     2500                10000
VLAN 105-B Tagged 105     General     True      False           OK     2500                10000
VLAN 20-A  Tagged 20      General     True      False           OK     2500                10000
VLAN 20-B  Tagged 20      General     True      False           OK     2500                10000
VLAN 201-A Tagged 201     General     True      False           OK     2500                10000
VLAN 201-B Tagged 201     General     True      False           OK     2500                10000
VLAN 30-A  Tagged 30      General     True      False           OK     2500                10000
VLAN 30-B  Tagged 30      General     True      False           OK     2500                10000
VLAN 301-A Tagged 301     General     True      False           OK     2500                10000
VLAN 301-B Tagged 301     General     True      False           OK     2500                10000
VLAN 40-A  Tagged 40      General     True      False           OK     2500                10000
VLAN 40-B  Tagged 40      General     True      False           OK     2500                10000
VLAN 401-A Tagged 401     General     True      False           OK     2500                10000
VLAN 401-B Tagged 401     General     True      False           OK     2500                10000
VLAN 50-A  Tagged 50      General     True      False           OK     2500                10000
VLAN 50-B  Tagged 50      General     True      False           OK     2500                10000
VLAN 501-A Tagged 501     General     True      False           OK     2500                10000
VLAN 501-B Tagged 501     General     True      False           OK     2500                10000


    Type: Fibre Channel


Name              Status Type         Typical Bandwidth Max Bandwidth Auto Login Redistribution Link Stability Interval
----              ------ ----         ----------------- ------------- ------------------------- -----------------------
3PAR SAN DA A     OK     DirectAttach 4000              8000          False                     0
3PAR SAN DA B     OK     DirectAttach 4000              8000          False                     0
3PAR SAN Fabric A OK     FabricAttach 4000              8000          True                      30
3PAR SAN Fabric B OK     FabricAttach 4000              8000          True                      30


</pre>
Get all available networks, and display a report.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVNetwork

#### SYNOPSIS

Retrieve Network resource(s).

#### SYNTAX

<pre><code> Get-HPOVNetwork [[-name] &lt;String&gt;] [[-type] &lt;String&gt;] [[-exportFile] &lt;String&gt;] [[-Report] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain a collection of network resources which have the specified type and/or name.  The default connection information is included in the returned network resources.

#### PARAMETERS


`-name [<String>]`

	The name of the network resource to be returned.  All network resources will be returned if omitted.  Supports '*' wildcard character. 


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


`-type [<String>]`

	The type of the network resource to be returned.  Valid types are "Ethernet" for Ethernet networks, "FC" or "FibreChannel" for Fibre Channel networks.  All network resources will be returned if omitted. 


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


`-exportFile [<String>]`

	Aliases  [-x, -export] 

 The full path and file name to export the JSON formatted definition of the networks to a file. The directory for the file is validated prior to execution and the function returns an error is the directory does not exist. 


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


`-Report [<SwitchParameter>]`

	Generate a report of the specific or all networks. 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Single Network
 <p> _**System.Array**_
 <p> Multiple Networks
         
 The matching network resources.
 <p>
#### RELATED LINKS

* [Set-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVNetwork) 
* [New-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetwork) 
* [Get-HPOVNetworkSets] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetworkSets)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $net41 = Get-HPOVNetwork -name "Net-41"

</pre>
Return the network resource with the name "Net-41"
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $ethNets = Get-HPOVNetwork -type Ethernet

</pre>
Return all the Ethernet network resources
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $ethNets = Get-HPOVNetwork VLAN_19*

</pre>
Return all Ethernet Networks that match 'VLAN_19*'.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVNetwork -exportFile "c:\myApplianceConfig\myNets.json"

</pre>
Exports all networks to the file myNets.json in JSON format.
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> Get-HPOVNetwork -x "c:\myApplianceConfig\myNets.json" -type Ethernet

</pre>
Exports only the ethernet networks to the file myNets.json.
 
<pre>-------------------------- EXAMPLE 6 --------------------------
        
PS C:\> Get-HPOVNetwork -Report
Ethernet Networks
-----------------

Name      VLAN ID Purpose Typical Bandwidth Max Bandwidth Smartlink Private Network Status
----      ------- ------- ----------------- ------------- --------- --------------- ------
VLAN 10-A      10 General              2500         10000      True           False OK
VLAN 10-B      10 General              2500         10000      True           False OK
VLAN 20-A      20 General              2500         10000      True           False OK
VLAN 20-B      20 General              2500         10000      True           False OK
VLAN 30-A      30 General              2500         10000      True           False OK
VLAN 30-B      30 General              2500         10000      True           False OK
VLAN 40-A      40 General              2500         10000      True           False OK
VLAN 40-B      40 General              2500         10000      True           False OK
VLAN 50-A      50 General              2500         10000      True           False OK
VLAN 50-B      50 General              2500         10000      True           False OK
VLAN 60-A      60 General              2500         10000      True           False OK
VLAN 60-B      60 General              2500         10000      True           False OK



FC Networks
-----------

Name                  Fabric Type  Uplink Bandwidth Link Stability Time (sec) Auto Login Redistribution Status
----                  -----------  ---------------- ------------------------- ------------------------- ------
DirectAttach Fabric A DirectAttach Auto                                     0                     False OK
DirectAttach Fabric B DirectAttach Auto                                     0                     False OK
Production Fabric A   FabricAttach Auto                                    30                      True OK
Production Fabric B   FabricAttach Auto                                    30                      True OK


</pre>
Get all available networks, and display a report.

            
            

***
<div align=right><a href="#Top">Top</a></div>



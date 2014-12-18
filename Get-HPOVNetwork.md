
<a name="top"></a>

#### <a href="#110">Library Version 1.10</a>
#### <a href="#120">Library Version 1.20</a>

<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVNetwork

#### SYNOPSIS

Retrieve Network resource(s).

#### SYNTAX

<pre><code>Get-HPOVNetwork [[-name] &lt;String&gt;] [[-type] &lt;String&gt;] [[-exportFile] &lt;String&gt;] [[-Report] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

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

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

Single Network

 
_System.Array_

Multiple Networks


#### RELATED LINKS

* [Set-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVNetwork) 
* [New-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVNetwork) 
* [Get-HPOVNetworkSets] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVNetworkSets)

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



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVNetwork

#### SYNOPSIS

Retrieve Network resource(s).

#### SYNTAX

<pre><code>Get-HPOVNetwork [[-name] &lt;String&gt;] [[-type] &lt;String&gt;] [[-exportFile] &lt;String&gt;] [[-Report] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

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

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

Single Network

 
_System.Array_

Multiple Networks


#### RELATED LINKS

* [Set-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVNetwork) 
* [New-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVNetwork) 
* [Get-HPOVNetworkSets] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVNetworkSets)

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



<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVLogicalInterconnect

#### SYNOPSIS

Retrieve Logical Interconnect resource(s).

#### SYNTAX

<pre><code> Get-HPOVLogicalInterconnect [[-Name] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;] [[-Export] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Retrieves a list of all Logical Interconnect or just specific ones via a query if the name parameter is provided.  The output can be sent to a file using the exportFile parameter.

#### PARAMETERS


`-Name [<String>]`

	The name of the Logical Interconnect to retrieve. 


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


`-Export [<String>]`

	Aliases [-x, -export] 

 The full path and file name to export the contents retrieved from the call to Get-HPOVLogicalInterconnect. 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this Cmdlet.**_
 <p> <p>

#### OUTPUTS
_**HPOneView.Networking.LogicalInterconnect [System.Management.Automation.PSCustomObject]**_
 <p> Single Logical Interconnect
 <p> _**System.Collections.ArrayList <HPOneView.Networking.LogicalInterconnect>**_
 <p> Multiple Logical Interconnects
 <p> _**A Logical Interconnect or collection of Logical Interconnects**_
 <p> <p>
#### RELATED LINKS

* [New-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLogicalInterconnectGroup) 
* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnectGroup) 
* [Get-HPOVInterconnect] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVInterconnect) 
* [Show-HPOVPortStatistics] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVPortStatistics)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVLogicalInterconnect

</pre>
Returns all Logical Interconnect defined on the appliance to standard output.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVLogicalInterconnect "Production"

</pre>
Returns just the Production Logical Interconnect object to standard output.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $myLogicalICs = Get-HPOVLogicalInterconnect

</pre>
Returns the Get-HPOVLogicalInterconnect query and stores it in the object $myLogicalICs
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVLogicalInterconnect -Export "c:\myApplianceConfig\LogicaICs.json"

</pre>
Returns the Get-HPOVLogicalInterconnect query results to the file c:\myApplianceConfig\LogicaICs.json

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVLogicalInterconnect

#### SYNOPSIS

Retrieve Logical Interconnect resource(s).

#### SYNTAX

<pre><code> Get-HPOVLogicalInterconnect [[-name] &lt;String&gt;] [[-exportFile] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVLogicalInterconnect [[-name] &lt;String&gt;] [[-Report] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Retrieves a list of all Logical Interconnect or just specific ones via a query if the name parameter is provided.  The output can be sent to a file using the exportFile parameter.

#### PARAMETERS


`-name [<String>]`

	The name of the Logical Interconnect to retrieve. 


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


`-exportFile [<String>]`

	Aliases [-x, -export] 

 The full path and file name to export the contents retrieved from the call to Get-HPOVLogicalInterconnect. 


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

	Aliases [-list] 

 Generate a report of all or a specific Logical Interconnect. 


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
 <p> Single Logical Interconnect
 <p> _**System.Array		**_
 <p> Multiple Logical Interconnects
 <p> _**A Logical Interconnect or collection of Logical Interconnects**_
 <p> <p>
#### RELATED LINKS

* [New-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLogicalInterconnectGroup) 
* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnectGroup) 
* [Get-HPOVInterconnect] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVInterconnect) 
* [Show-HPOVPortStatistics] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVPortStatistics)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVLogicalInterconnect

</pre>
Returns all Logical Interconnect defined on the appliance to standard output.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVLogicalInterconnect "Production"

</pre>
Returns just the Production Logical Interconnect object to standard output.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $myLogicalICs = Get-HPOVLogicalInterconnect

</pre>
Returns the Get-HPOVLogicalInterconnect query and stores it in the object $myLogicalICs
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVLogicalInterconnect -exportFile "c:\myApplianceConfig\LogicaICs.json"

</pre>
Returns the Get-HPOVLogicalInterconnect query results to the file c:\myApplianceConfig\LogicaICs.json
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> Get-HPOVLogicalInterconnect -report
Name     Status Stacking health       LIG   Consistency state
----     ------ ---------------       ---   -----------------
Encl1-LI OK     Redundantly Connected MyLIG Consistent

        Interconnect Name     Module                               Serial Number Firmware Version
----- -----------------     ------                               ------------- ----------------
        Encl1, interconnect 1 HP VC FlexFabric 10Gb/24-Port Module WECFSED100    4.10
        Encl1, interconnect 2 HP VC FlexFabric 10Gb/24-Port Module WECFSED101    4.10

==================================================================================================================
        
Name     Status Stacking health       LIG   Consistency state
----     ------ ---------------       ---   -----------------
Encl2-LI OK     Redundantly Connected MyLIG Consistent

        Interconnect Name     Module                               Serial Number Firmware Version
----- -----------------     ------                               ------------- ----------------
        Encl2, interconnect 1 HP VC FlexFabric 10Gb/24-Port Module WECFSED100    4.10
        Encl2, interconnect 2 HP VC FlexFabric 10Gb/24-Port Module WECFSED101    4.10


</pre>
Generate a report of all Logical Interconnects

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVLogicalInterconnect

#### SYNOPSIS

Retrieve Logical Interconnect resource(s).

#### SYNTAX

<pre><code> Get-HPOVLogicalInterconnect [[-name] &lt;String&gt;] [[-exportFile] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVLogicalInterconnect [[-name] &lt;String&gt;] [[-Report] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Retrieves a list of all Logical Interconnect or just specific ones via a query if the name parameter is provided.  The output can be sent to a file using the exportFile parameter.

#### PARAMETERS


`-name [<String>]`

	The name of the Logical Interconnect to retrieve. 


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


`-exportFile [<String>]`

	Aliases [-x, -export] 

 The full path and file name to export the contents retrieved from the call to Get-HPOVLogicalInterconnect. 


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

	Aliases [-list] 

 Generate a report of all or a specific Logical Interconnect. 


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
 <p> Single Logical Interconnect
 <p> _**System.Array		**_
 <p> Multiple Logical Interconnects
 <p> _**A Logical Interconnect or collection of Logical Interconnects**_
 <p> <p>
#### RELATED LINKS

* [New-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLogicalInterconnectGroup) 
* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnectGroup) 
* [Get-HPOVInterconnect] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVInterconnect)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVLogicalInterconnect

</pre>
Returns all Logical Interconnect defined on the appliance to standard output.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVLogicalInterconnect "Production"

</pre>
Returns just the Production Logical Interconnect object to standard output.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $myLogicalICs = Get-HPOVLogicalInterconnect

</pre>
Returns the Get-HPOVLogicalInterconnect query and stores it in the object $myLogicalICs
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVLogicalInterconnect -exportFile "c:\myApplianceConfig\LogicaICs.json"

</pre>
Returns the Get-HPOVLogicalInterconnect query results to the file c:\myApplianceConfig\LogicaICs.json
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> Get-HPOVLogicalInterconnect -report
Name     Status Stacking health       LIG   Consistency state
----     ------ ---------------       ---   -----------------
Encl1-LI OK     Redundantly Connected MyLIG Consistent

        Interconnect Name     Module                               Serial Number Firmware Version
----- -----------------     ------                               ------------- ----------------
        Encl1, interconnect 1 HP VC FlexFabric 10Gb/24-Port Module WECFSED100    4.10
        Encl1, interconnect 2 HP VC FlexFabric 10Gb/24-Port Module WECFSED101    4.10

==================================================================================================================
        
Name     Status Stacking health       LIG   Consistency state
----     ------ ---------------       ---   -----------------
Encl2-LI OK     Redundantly Connected MyLIG Consistent

        Interconnect Name     Module                               Serial Number Firmware Version
----- -----------------     ------                               ------------- ----------------
        Encl2, interconnect 1 HP VC FlexFabric 10Gb/24-Port Module WECFSED100    4.10
        Encl2, interconnect 2 HP VC FlexFabric 10Gb/24-Port Module WECFSED101    4.10


</pre>
Generate a report of all Logical Interconnects

            
            

***
<div align=right><a href="#Top">Top</a></div>



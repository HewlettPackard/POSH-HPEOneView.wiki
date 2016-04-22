<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Show-HPOVLogicalInterconnectMacTable

#### SYNOPSIS

Show the MAC Table for Logical Interconnect resource(s).

#### SYNTAX

<pre><code> Show-HPOVLogicalInterconnectMacTable [[-LogicalInterconnect] &lt;Object&gt;] [[-network] &lt;String&gt;] [[-Export] &lt;String&gt;] [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Show-HPOVLogicalInterconnectMacTable [-LogicalInterconnect] &lt;Object&gt; [[-network] &lt;String&gt;] [[-Export] &lt;String&gt;] [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Show-HPOVLogicalInterconnectMacTable [[-LogicalInterconnect] &lt;Object&gt;] [[-MacAddress] &lt;String&gt;] [[-Export] &lt;String&gt;] [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will help show the MAC Table of Logical Interconnect resources.  The REST API currently limits the first 100 MAC addresses from the MAC table, regardless of the number of MAC Addresses learned in the table.

Use the -Network parameter to specify the Network Name to display learned MAC Addresses.  You can export the results to a CSV file, by providing the full path and filename to export to, using the -ExportFile parameter.

To display the results in a formatted list, use the -List parameter.

#### PARAMETERS


`-LogicalInterconnect [<Object>]`

	Aliases [-name, -li] 

 The Name, URI, Logical Interconnect Resource or an array of either to display the MAC Address tables from. 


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


`-network [<String>]`

	Provide the Network Name to filter the MAC Table results for. 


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


`-MacAddress [<String>]`

	Provide a MAC Address to locate in the MAC Table. 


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


`-Export [<String>]`

	Aliases [-x, -exportFile] 

 Export to a CSV, provide the full path and filename. 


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


`-ApplianceConnection [<Array>]`

	Aliases [-Appliance] 

  
 Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). 
  
 Default Value: ${Global:ConnectSessions} 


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
<td>${Global:ConnectedSessions} </td></tr>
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
 <p> Logical Inteconnect URI or Name
 <p> _**System.Array**_
 <p> An Array of Logical Interconnect resource URI's, Names or Objects.
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Logical Interconnect Resource Object
 <p>

#### OUTPUTS
_**System.Array**_
 <p> Collection of MAC Address Table entries.
 <p>
#### RELATED LINKS

* [Get-HPOVLogicalInterconnect] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnect) 
* [Get-HPOVInterconnect] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVInterconnect) 
* [Show-HPOVPortStatistics] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVPortStatistics)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Show-HPOVLogicalInterconnectMacTable

</pre>
Return as many MAC Addresses allowed by the API for all Logical Interconnect resources.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Show-HPOVLogicalInterconnectMacTable -network VLAN100 -ApplianceConnection MyAppliance1.domain.com
Done. 1 logical interconnect group(s) found.
Done. 1 network resource(s) found.
    
Enclosure Interconnect    Interface Address           Type    Network   VLAN
--------- ------------    --------- -------           ----    -------   ----
Encl1      interconnect 2 LAG 27    38:22:D6:35:5A:62 Learned VLAN100  30
Encl1      interconnect 1 LAG 26    38:22:D6:35:5A:62 Learned VLAN100  30
Encl1      interconnect 1 LAG 26    78:AC:C0:72:E5:D9 Learned VLAN100  30


</pre>
Display all available MAC Addresses learned in 'VLAN100' network in all Logical Interconnect resources, and display in a formatted table.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Show-HPOVLogicalInterconnectMacTable -network VLAN100 -exportfile C:\reports\Encl1-LI_vlan100_mactable.csv

</pre>
Retrieve the available MAC Addresses learned in 'VLAN100' network, and export to C:\reports\Encl1-LI_vlan100_mactable.csv

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Show-HPOVLogicalInterconnectMacTable

#### SYNOPSIS

Show the MAC Table for Logical Interconnect resource(s).

#### SYNTAX

<pre><code> Show-HPOVLogicalInterconnectMacTable [[-LogicalInterconnect] &lt;Object&gt;] [[-network] &lt;String&gt;] [[-exportFile] &lt;String&gt;] [[-List] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Show-HPOVLogicalInterconnectMacTable [[-LogicalInterconnect] &lt;Object&gt;] [[-MacAddress] &lt;String&gt;] [[-exportFile] &lt;String&gt;] [[-List] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will help show the MAC Table of Logical Interconnect resources.  The REST API currently limits the first 100 MAC addresses from the MAC table, regardless of the number of MAC Addresses learned in the table.

Use the -Network parameter to specify the Network Name to display learned MAC Addresses.  You can export the results to a CSV file, by providing the full path and filename to export to, using the -ExportFile parameter.

To display the results in a formatted list, use the -List parameter.

#### PARAMETERS


`-LogicalInterconnect [<Object>]`

	Aliases [-name, -li] 

 The Name, URI, Logical Interconnect Resource or an array of either to display the MAC Address tables from. 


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


`-network [<String>]`

	Provide the Network Name to filter the MAC Table results for. 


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


`-MacAddress [<String>]`

	Provide a MAC Address to locate in the MAC Table. 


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

	Aliases [-x, -export] 

 Export to a CSV, provide the full path and filename. 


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


`-List [<SwitchParameter>]`

	Display the results in a formatted table. 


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
_**System.String**_
 <p> Logical Inteconnect URI or Name
 <p> _**System.Array**_
 <p> An Array of Logical Interconnect resource URI's, Names or Objects.
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Logical Interconnect Resource Object
 <p>

#### OUTPUTS
_**System.Array**_
 <p> Collection of MAC Address Table entries.
 <p>
#### RELATED LINKS

* [Get-HPOVLogicalInterconnect] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnect) 
* [Get-HPOVInterconnect] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVInterconnect) 
* [Show-HPOVPortStatistics] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVPortStatistics)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Show-HPOVLogicalInterconnectMacTable

</pre>
Return as many MAC Addresses allowed by the API for all Logical Interconnect resources.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Show-HPOVLogicalInterconnectMacTable -network VLAN100 -list
Done. 1 logical interconnect group(s) found.
Done. 1 network resource(s) found.
    
Enclosure Interconnect    Interface Address           Type    Network   VLAN
--------- ------------    --------- -------           ----    -------   ----
Encl1      interconnect 2 LAG 27    38:22:D6:35:5A:62 Learned VLAN100  30
Encl1      interconnect 1 LAG 26    38:22:D6:35:5A:62 Learned VLAN100  30
Encl1      interconnect 1 LAG 26    78:AC:C0:72:E5:D9 Learned VLAN100  30


</pre>
Display all available MAC Addresses learned in 'VLAN100' network in all Logical Interconnect resources, and display in a formatted table.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Show-HPOVLogicalInterconnectMacTable -network VLAN100 -exportfile C:\reports\Encl1-LI_vlan100_mactable.csv

</pre>
Retrieve the available MAC Addresses learned in 'VLAN100' network, and export to C:\reports\Encl1-LI_vlan100_mactable.csv

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Show-HPOVLogicalInterconnectMacTable

#### SYNOPSIS

Show the MAC Table for Logical Interconnect resource(s).

#### SYNTAX

<pre><code> Show-HPOVLogicalInterconnectMacTable [[-LogicalInterconnect] &lt;Object&gt;] [[-network] &lt;String&gt;] [[-exportFile] &lt;String&gt;] [[-List] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Show-HPOVLogicalInterconnectMacTable [[-LogicalInterconnect] &lt;Object&gt;] [[-MacAddress] &lt;String&gt;] [[-exportFile] &lt;String&gt;] [[-List] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will help show the MAC Table of Logical Interconnect resources.  The REST API currently limits the first 100 MAC addresses from the MAC table, regardless of the number of MAC Addresses learned in the table.

Use the -Network parameter to specify the Network Name to display learned MAC Addresses.  You can export the results to a CSV file, by providing the full path and filename to export to, using the -ExportFile parameter.

To display the results in a formatted list, use the -List parameter.

#### PARAMETERS


`-LogicalInterconnect [<Object>]`

	Aliases [-name, -li] 

 The Name, URI, Logical Interconnect Resource or an array of either to display the MAC Address tables from. 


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


`-network [<String>]`

	Provide the Network Name to filter the MAC Table results for. 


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


`-MacAddress [<String>]`

	Provide a MAC Address to locate in the MAC Table. 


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

	Aliases [-x, -export] 

 Export to a CSV, provide the full path and filename. 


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


`-List [<SwitchParameter>]`

	Display the results in a formatted table. 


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
_**System.String**_
 <p> Logical Inteconnect URI or Name
 <p> _**System.Array**_
 <p> An Array of Logical Interconnect resource URI's, Names or Objects.
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Logical Interconnect Resource Object
 <p>

#### OUTPUTS
_**System.Array**_
 <p> Collection of MAC Address Table entries.
 <p>
#### RELATED LINKS

* [Get-HPOVLogicalInterconnect] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnect)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Show-HPOVLogicalInterconnectMacTable

</pre>
Return as many MAC Addresses allowed by the API for all Logical Interconnect resources.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Show-HPOVLogicalInterconnectMacTable -network VLAN100 -list
Done. 1 logical interconnect group(s) found.
Done. 1 network resource(s) found.
    
Enclosure Interconnect    Interface Address           Type    Network   VLAN
--------- ------------    --------- -------           ----    -------   ----
Encl1      interconnect 2 LAG 27    38:22:D6:35:5A:62 Learned VLAN100  30
Encl1      interconnect 1 LAG 26    38:22:D6:35:5A:62 Learned VLAN100  30
Encl1      interconnect 1 LAG 26    78:AC:C0:72:E5:D9 Learned VLAN100  30


Done. 3 mac table entry(ies) found.


</pre>
Display all available MAC Addresses learned in 'VLAN100' network in all Logical Interconnect resources, and display in a formatted table.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Show-HPOVLogicalInterconnectMacTable -network VLAN100 -exportfile C:\reports\Encl1-LI_vlan100_mactable.csv
Done. 1 logical interconnect group(s) found.
Done. 1 network resource(s) found.
Done. 3 mac table entry(ies) found.


</pre>
Retrieve the available MAC Addresses learned in 'VLAN100' network, and export to C:\reports\Encl1-LI_vlan100_mactable.csv

            
            

***
<div align=right><a href="#Top">Top</a></div>



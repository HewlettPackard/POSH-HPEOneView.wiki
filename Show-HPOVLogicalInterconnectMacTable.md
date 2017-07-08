<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Show-HPOVLogicalInterconnectMacTable
<p>
Show the MAC Table for Logical Interconnect resource(s).

### SYNTAX
<p>
<pre><code>Show-HPOVLogicalInterconnectMacTable [-InputObject] &lt;Object&gt; [-network] &lt;String&gt; [-Export] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Show-HPOVLogicalInterconnectMacTable [-InputObject] &lt;Object&gt; [-network] &lt;String&gt; [-Export] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Show-HPOVLogicalInterconnectMacTable [-InputObject] &lt;Object&gt; [-MacAddress] &lt;String&gt; [-Export] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This cmdlet will help show the MAC Table of Logical Interconnect resources.  The REST API currently limits the first 100 MAC addresses from the MAC table, regardless of the number of MAC Addresses learned in the table.

Use the -Network parameter to specify the Network Name to display learned MAC Addresses.  You can export the results to a CSV file, by providing the full path and filename to export to, using the -ExportFile parameter.

To display the results in a formatted list, use the -List parameter.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Export &lt;String&gt;<p>
Aliases [-x, -exportFile]
Export to a CSV, provide the full path and filename.

<table><tbody><tr><td>Aliases</td><td>x, ExportFile</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -InputObject &lt;Object&gt;<p>
Aliases [-name, -li, -LogicalInterconnect]
The Name, URI, Logical Interconnect Resource or an array of either to display the MAC Address tables from.

<table><tbody><tr><td>Aliases</td><td>name, li, LogicalInterconnect</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -MacAddress &lt;String&gt;<p>
Provide a MAC Address to locate in the MAC Table.

<table><tbody><tr><td>Aliases</td><td>mac</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -network &lt;String&gt;<p>
Provide the Network Name to filter the MAC Table results for.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Collections.ArrayList **_
 An Array of Logical Interconnect resource URI's, Names or Objects
 _**System.Management.Automation.PSCustomObject**_
 Logical Interconnect Resource Object



### Return Values

_**System.Collections.ArrayList **_
 
Collection of MAC Address Table entries


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Show-HPOVLogicalInterconnectMacTable
</pre>
Return as many MAC Addresses allowed by the API for all Logical Interconnect resources.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Show-HPOVLogicalInterconnectMacTable -network VLAN100
Enclosure Interconnect    Interface Address           Type    Network   VLAN
--------- ------------    --------- -------           ----    -------   ----
Encl1      interconnect 2 LAG 27    38:22:D6:35:5A:62 Learned VLAN100  30
Encl1      interconnect 1 LAG 26    38:22:D6:35:5A:62 Learned VLAN100  30
Encl1      interconnect 1 LAG 26    78:AC:C0:72:E5:D9 Learned VLAN100  30

</pre>
Display all available MAC Addresses learned in 'VLAN100' network in all Logical Interconnect resources, and display in a formatted table.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> Show-HPOVLogicalInterconnectMacTable -network VLAN100 -exportfile C:\reports\Encl1-LI_vlan100_mactable.csv
</pre>
Retrieve the available MAC Addresses learned in 'VLAN100' network, and export to C:\reports\Encl1-LI_vlan100_mactable.csv



### Related Links

* [Get-HPOVLogicalInterconnect](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnect)
* [Get-HPOVInterconnect](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVInterconnect)
* [Show-HPOVPortStatistics](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVPortStatistics)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## Show-HPOVLogicalInterconnectMacTable
<p>
Show the MAC Table for Logical Interconnect resource(s).

### SYNTAX
<p>
<pre><code>Show-HPOVLogicalInterconnectMacTable [-InputObject] &lt;Object&gt; [-network] &lt;String&gt; [-Export] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Show-HPOVLogicalInterconnectMacTable [-InputObject] &lt;Object&gt; [-network] &lt;String&gt; [-Export] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Show-HPOVLogicalInterconnectMacTable [-InputObject] &lt;Object&gt; [-MacAddress] &lt;String&gt; [-Export] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This cmdlet will help show the MAC Table of Logical Interconnect resources.  The REST API currently limits the first 100 MAC addresses from the MAC table, regardless of the number of MAC Addresses learned in the table.

Use the -Network parameter to specify the Network Name to display learned MAC Addresses.  You can export the results to a CSV file, by providing the full path and filename to export to, using the -ExportFile parameter.

To display the results in a formatted list, use the -List parameter.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Export &lt;String&gt;<p>
Aliases [-x, -exportFile]
Export to a CSV, provide the full path and filename.

<table><tbody><tr><td>Aliases</td><td>x, ExportFile</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -InputObject &lt;Object&gt;<p>
Aliases [-name, -li, -LogicalInterconnect]
The Name, URI, Logical Interconnect Resource or an array of either to display the MAC Address tables from.

<table><tbody><tr><td>Aliases</td><td>name, li, LogicalInterconnect</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -MacAddress &lt;String&gt;<p>
Provide a MAC Address to locate in the MAC Table.

<table><tbody><tr><td>Aliases</td><td>mac</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -network &lt;String&gt;<p>
Provide the Network Name to filter the MAC Table results for.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Collections.ArrayList **_
 An Array of Logical Interconnect resource URI's, Names or Objects
 _**System.Management.Automation.PSCustomObject**_
 Logical Interconnect Resource Object



### Return Values

_**System.Collections.ArrayList **_
 
Collection of MAC Address Table entries


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Show-HPOVLogicalInterconnectMacTable
</pre>
Return as many MAC Addresses allowed by the API for all Logical Interconnect resources.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Show-HPOVLogicalInterconnectMacTable -network VLAN100
Enclosure Interconnect    Interface Address           Type    Network   VLAN
--------- ------------    --------- -------           ----    -------   ----
Encl1      interconnect 2 LAG 27    38:22:D6:35:5A:62 Learned VLAN100  30
Encl1      interconnect 1 LAG 26    38:22:D6:35:5A:62 Learned VLAN100  30
Encl1      interconnect 1 LAG 26    78:AC:C0:72:E5:D9 Learned VLAN100  30

</pre>
Display all available MAC Addresses learned in 'VLAN100' network in all Logical Interconnect resources, and display in a formatted table.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> Show-HPOVLogicalInterconnectMacTable -network VLAN100 -exportfile C:\reports\Encl1-LI_vlan100_mactable.csv
</pre>
Retrieve the available MAC Addresses learned in 'VLAN100' network, and export to C:\reports\Encl1-LI_vlan100_mactable.csv



### Related Links

* [Get-HPOVLogicalInterconnect](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnect)
* [Get-HPOVInterconnect](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVInterconnect)
* [Show-HPOVPortStatistics](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVPortStatistics)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## Show-HPOVLogicalInterconnectMacTable
<p>
Show the MAC Table for Logical Interconnect resource(s).

### SYNTAX
<p>
<pre><code>Show-HPOVLogicalInterconnectMacTable [-LogicalInterconnect] &lt;Object&gt; [-Network] &lt;String&gt; [-Export] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Show-HPOVLogicalInterconnectMacTable [-LogicalInterconnect] &lt;Object&gt; [-Network] &lt;String&gt; [-Export] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Show-HPOVLogicalInterconnectMacTable [-LogicalInterconnect] &lt;Object&gt; [-MacAddress] &lt;String&gt; [-Export] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This Cmdlet will help show the MAC Table of Logical Interconnect resources.  The REST API currently limits the first 100 MAC addresses from the MAC table, regardless of the number of MAC Addresses learned in the table.

Use the -Network parameter to specify the Network Name to display learned MAC Addresses.  You can export the results to a CSV file, by providing the full path and filename to export to, using the -ExportFile parameter.

To display the results in a formatted list, use the -List parameter.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Export &lt;String&gt;<p>
Aliases [-x, -exportFile]
Export to a CSV, provide the full path and filename.

<table><tbody><tr><td>Aliases</td><td>x, ExportFile</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -LogicalInterconnect &lt;Object&gt;<p>
Aliases [-name, -li]
The Name, URI, Logical Interconnect Resource or an array of either to display the MAC Address tables from.

<table><tbody><tr><td>Aliases</td><td>name, li</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -MacAddress &lt;String&gt;<p>
Provide a MAC Address to locate in the MAC Table.

<table><tbody><tr><td>Aliases</td><td>mac</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Network &lt;String&gt;<p>
Provide the Network Name to filter the MAC Table results for.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.String**_
 Logical Inteconnect URI or Name

 _**System.Array**_
 An Array of Logical Interconnect resource URI's, Names or Objects.

 _**System.Management.Automation.PSCustomObject**_
 Logical Interconnect Resource Object



### Return Values

_**System.Array**_
 
Collection of MAC Address Table entries.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Show-HPOVLogicalInterconnectMacTable
</pre>
Return as many MAC Addresses allowed by the API for all Logical Interconnect resources.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Show-HPOVLogicalInterconnectMacTable -network VLAN100
Done. 1 logical interconnect group(s) found.
Done. 1 network resource(s) found.
    
Enclosure Interconnect    Interface Address           Type    Network   VLAN
--------- ------------    --------- -------           ----    -------   ----
Encl1      interconnect 2 LAG 27    38:22:D6:35:5A:62 Learned VLAN100  30
Encl1      interconnect 1 LAG 26    38:22:D6:35:5A:62 Learned VLAN100  30
Encl1      interconnect 1 LAG 26    78:AC:C0:72:E5:D9 Learned VLAN100  30

</pre>
Display all available MAC Addresses learned in 'VLAN100' network in all Logical Interconnect resources, and display in a formatted table.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> Show-HPOVLogicalInterconnectMacTable -network VLAN100 -exportfile C:\reports\Encl1-LI_vlan100_mactable.csv
</pre>
Retrieve the available MAC Addresses learned in 'VLAN100' network, and export to C:\reports\Encl1-LI_vlan100_mactable.csv



### Related Links

* [Get-HPOVLogicalInterconnect](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnect)
* [Get-HPOVInterconnect](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVInterconnect)
* [Show-HPOVPortStatistics](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVPortStatistics)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

## Show-HPOVLogicalInterconnectMacTable
<p>
Show the MAC Table for Logical Interconnect resource(s).

### SYNTAX
<p>
<pre><code>Show-HPOVLogicalInterconnectMacTable[ [-LogicalInterconnect] &lt;LogicalInterconnect&gt;][ [-network] &lt;network&gt;][ [-exportFile] &lt;exportFile&gt;][ [-List] &lt;List&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Show-HPOVLogicalInterconnectMacTable[ [-LogicalInterconnect] &lt;LogicalInterconnect&gt;][ [-MacAddress] &lt;MacAddress&gt;][ [-exportFile] &lt;exportFile&gt;][ [-List] &lt;List&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This cmdlet will help show the MAC Table of Logical Interconnect resources.  The REST API currently limits the first 100 MAC addresses from the MAC table, regardless of the number of MAC Addresses learned in the table.

Use the -Network parameter to specify the Network Name to display learned MAC Addresses.  You can export the results to a CSV file, by providing the full path and filename to export to, using the -ExportFile parameter.

To display the results in a formatted list, use the -List parameter.


### Parameters

-LogicalInterconnect &lt;LogicalInterconnect&gt;<p>
Aliases [-name, -li]
The Name, URI, Logical Interconnect Resource or an array of either to display the MAC Address tables from.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -network &lt;network&gt;<p>
Provide the Network Name to filter the MAC Table results for.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -MacAddress &lt;MacAddress&gt;<p>
Provide a MAC Address to locate in the MAC Table.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -exportFile &lt;exportFile&gt;<p>
Aliases [-x, -export]
Export to a CSV, provide the full path and filename.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -List &lt;List&gt;<p>
Display the results in a formatted table.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.String**_
 Logical Inteconnect URI or Name
 _**System.Array**_
 An Array of Logical Interconnect resource URI's, Names or Objects.
 _**System.Management.Automation.PSCustomObject**_
 Logical Interconnect Resource Object


### Return Values

_**System.Array**_
 
Collection of MAC Address Table entries.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Show-HPOVLogicalInterconnectMacTable
</pre>
Return as many MAC Addresses allowed by the API for all Logical Interconnect resources.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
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


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> Show-HPOVLogicalInterconnectMacTable -network VLAN100 -exportfile C:\reports\Encl1-LI_vlan100_mactable.csv
</pre>
Retrieve the available MAC Addresses learned in 'VLAN100' network, and export to C:\reports\Encl1-LI_vlan100_mactable.csv



### Related Links

* [Get-HPOVLogicalInterconnect](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnect)
* [Get-HPOVInterconnect](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVInterconnect)
* [Show-HPOVPortStatistics](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVPortStatistics)


***
<div align=right><a href="#Top">Top</a></div>

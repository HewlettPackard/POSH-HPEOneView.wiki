<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
<a name="2.00"></a>
### <u>HPE OneView 2.00 Library</u>
<p>
## Get-HPOVNetworkSet
<p>
Retrieve Network Set resource(s).
### SYNTAX
<p>
<pre><code>Get-HPOVNetworkSet [-Name] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Get-HPOVNetworkSet [-Name] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [-ExportFile] &lt;String&gt; [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
Retrieves a list of all Network Sets or just specific Networks Sets via a query if the name parameter is provided.  The Network Set output can be sent to a file using the exportFile parameter.

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>x, export</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ExportFile &lt;String&gt;<p>
Aliases [-x, -export]

The full path and file name to export the contents retrieved from the call to Get-HPOVNetworkSet.

<table><tbody><tr><td>Aliases</td><td>x, export</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
The name of the Network Set to retrieve.

<table><tbody><tr><td>Aliases</td><td>x, export</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_
<p> <p>### Return Values

_**System.Management.Automation.PSCustomObject**_
<p> Single Network Set
<p> _**System.Array**_
<p> Multiple Network Sets
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVNetworkSet
</pre><p>
Returns all Network Sets defined on the appliance to standard output.

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVNetworkSet "Production"
</pre><p>
Returns just the Production Network Set object to standard output.

 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> $myNetSets = Get-HPOVNetworkSet
</pre><p>
Returns the Get-HPOVNetworkSet query and stores it in the object $myNetSets

 <pre> -------------------------- EXAMPLE 4 --------------------------<p>
PS C:\> Get-HPOVNetworkSet -exportFile "c:\myApplianceConfig\Network-Sets.json"
</pre><p>
Returns the Get-HPOVNetworkSet query results to the file c:\myApplianceConfig\Network-Sets.json

### Related Links

* [New-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetworkSet)
* [Get-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)

<div align=right><a href="#Top">Top</a></div>

<a name="1.20"></a>
### <u>HPE OneView 1.20 Library</u>
<p>
## Get-HPOVNetworkSet
<p>
Retrieve Network Set resource(s).
### SYNTAX
<p>
<pre><code>Get-HPOVNetworkSet[ [-name] &lt;name&gt;][ [-List] &lt;List&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Get-HPOVNetworkSet[ [-name] &lt;name&gt;][ [-exportFile] &lt;exportFile&gt;] [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
Retrieves a list of all Network Sets or just specific Networks Sets via a query if the name
parameter is provided.  The Network Set output can be sent to a file using the exportFile parameter.

### Parameters

-name &lt;name&gt;<p>
The name of the Network Set to retrieve.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -List &lt;List&gt;<p>
Display Network Set information in a formatted table.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -exportFile &lt;exportFile&gt;<p>
Aliases [-x, -export]
The full path and file name to export the contents retrieved from the call to Get-HPOVNetworkSet.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
<p> <p>### Return Values

_**System.Management.Automation.PSCustomObject**_
<p>       Single Network Set
<p> _**System.Array**_
<p> Multiple Network Sets
<p> _**A Network Set or Network Sets collection object.**_
<p> 
 A Network Set or Network Sets collection object.
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVNetworkSet
</pre><p>
Returns all Network Sets defined on the appliance to standard output.

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVNetworkSet "Production"
</pre><p>
Returns just the Production Network Set object to standard output.

 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> $myNetSets = Get-HPOVNetworkSet
</pre><p>
Returns the Get-HPOVNetworkSet query and stores it in the object $myNetSets

 <pre> -------------------------- EXAMPLE 4 --------------------------<p>
PS C:\> Get-HPOVNetworkSet -exportFile "c:\myApplianceConfig\Network-Sets.json"
</pre><p>
Returns the Get-HPOVNetworkSet query results to the file c:\myApplianceConfig\Network-Sets.json

### Related Links

* [New-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetworkSet)
* [Get-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)

<div align=right><a href="#Top">Top</a></div>


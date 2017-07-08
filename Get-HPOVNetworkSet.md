<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Get-HPOVNetworkSet
<p>
Retrieve Network Set resource(s).

### SYNTAX
<p>
<pre><code>Get-HPOVNetworkSet [-Name] &lt;String&gt;[ [-Scope] &lt;HPOneView.Appliance.ScopeCollection&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Get-HPOVNetworkSet [-Name] &lt;String&gt;[ [-Scope] &lt;HPOneView.Appliance.ScopeCollection&gt;][ [-Label] &lt;String&gt;] [-ApplianceConnection] &lt;Object&gt; [-ExportFile] &lt;String&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Get-HPOVNetworkSet[ [-Label] &lt;String&gt;] [-ApplianceConnection] &lt;Object&gt; [-ExportFile] &lt;String&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Retrieves a list of all Network Sets or just specific Networks Sets via a query if the name parameter is provided.  The Network Set output can be sent to a file using the exportFile parameter.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ExportFile &lt;String&gt;<p>
Aliases [-x, -export]

The full path and file name to export the contents retrieved from the call to Get-HPOVNetworkSet.

<table><tbody><tr><td>Aliases</td><td>x, export</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Label &lt;String&gt;<p>
Specify the label associated with resources.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
The name of the Network Set to retrieve.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Scope &lt;HPOneView.Appliance.ScopeCollection&gt;<p>
Specify the scope object the resource is associated with.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**HPOneView.Networking.NetworkSet [System.Management.Automation.PSCustomObject]**_
 
Single Network Set

 _**System.Collections.ArrayList &lt;HPOneView.Networking.NetworkSet&gt;**_
 
Multiple Network Sets



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVNetworkSet
</pre>
Returns all Network Sets defined on the appliance to standard output.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVNetworkSet -Name "Production"
</pre>
Returns just the Production Network Set object to standard output.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> $myNetSets = Get-HPOVNetworkSet
</pre>
Returns the Get-HPOVNetworkSet query and stores it in the object $myNetSets


 <pre> -------------------------- EXAMPLE 4 --------------------------<p>
PS C:\> Get-HPOVNetworkSet -exportFile "c:\myApplianceConfig\Network-Sets.json"
</pre>
Returns the Get-HPOVNetworkSet query results to the file c:\myApplianceConfig\Network-Sets.json



### Related Links

* [New-HPOVNetworkSet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetworkSet)
* [Get-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## Get-HPOVNetworkSet
<p>
Retrieve Network Set resource(s).

### SYNTAX
<p>
<pre><code>Get-HPOVNetworkSet [-Name] &lt;String&gt;[ [-Scope] &lt;HPOneView.Appliance.ScopeCollection&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Get-HPOVNetworkSet [-Name] &lt;String&gt;[ [-Scope] &lt;HPOneView.Appliance.ScopeCollection&gt;][ [-Label] &lt;String&gt;] [-ApplianceConnection] &lt;Object&gt; [-ExportFile] &lt;String&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Get-HPOVNetworkSet[ [-Label] &lt;String&gt;] [-ApplianceConnection] &lt;Object&gt; [-ExportFile] &lt;String&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Retrieves a list of all Network Sets or just specific Networks Sets via a query if the name parameter is provided.  The Network Set output can be sent to a file using the exportFile parameter.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ExportFile &lt;String&gt;<p>
Aliases [-x, -export]

The full path and file name to export the contents retrieved from the call to Get-HPOVNetworkSet.

<table><tbody><tr><td>Aliases</td><td>x, export</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Label &lt;String&gt;<p>
Specify the label associated with resources.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
The name of the Network Set to retrieve.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Scope &lt;HPOneView.Appliance.ScopeCollection&gt;<p>
Specify the scope object the resource is associated with.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**HPOneView.Networking.NetworkSet [System.Management.Automation.PSCustomObject]**_
 
Single Network Set

 _**System.Collections.ArrayList &lt;HPOneView.Networking.NetworkSet&gt;**_
 
Multiple Network Sets



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVNetworkSet
</pre>
Returns all Network Sets defined on the appliance to standard output.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVNetworkSet -Name "Production"
</pre>
Returns just the Production Network Set object to standard output.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> $myNetSets = Get-HPOVNetworkSet
</pre>
Returns the Get-HPOVNetworkSet query and stores it in the object $myNetSets


 <pre> -------------------------- EXAMPLE 4 --------------------------<p>
PS C:\> Get-HPOVNetworkSet -exportFile "c:\myApplianceConfig\Network-Sets.json"
</pre>
Returns the Get-HPOVNetworkSet query results to the file c:\myApplianceConfig\Network-Sets.json



### Related Links

* [New-HPOVNetworkSet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetworkSet)
* [Get-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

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

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ExportFile &lt;String&gt;<p>
Aliases [-x, -export]

The full path and file name to export the contents retrieved from the call to Get-HPOVNetworkSet.

<table><tbody><tr><td>Aliases</td><td>x, export</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
The name of the Network Set to retrieve.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_
 


### Return Values

_**System.Management.Automation.PSCustomObject**_
 
Single Network Set

 _**System.Array**_
 
Multiple Network Sets



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVNetworkSet
</pre>
Returns all Network Sets defined on the appliance to standard output.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVNetworkSet "Production"
</pre>
Returns just the Production Network Set object to standard output.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> $myNetSets = Get-HPOVNetworkSet
</pre>
Returns the Get-HPOVNetworkSet query and stores it in the object $myNetSets


 <pre> -------------------------- EXAMPLE 4 --------------------------<p>
PS C:\> Get-HPOVNetworkSet -exportFile "c:\myApplianceConfig\Network-Sets.json"
</pre>
Returns the Get-HPOVNetworkSet query results to the file c:\myApplianceConfig\Network-Sets.json



### Related Links

* [New-HPOVNetworkSet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetworkSet)
* [Get-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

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

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -List &lt;List&gt;<p>
Display Network Set information in a formatted table.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -exportFile &lt;exportFile&gt;<p>
Aliases [-x, -export]
The full path and file name to export the contents retrieved from the call to Get-HPOVNetworkSet.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**System.Management.Automation.PSCustomObject**_
 
      Single Network Set

 _**System.Array**_
 
Multiple Network Sets

 _**A Network Set or Network Sets collection object.**_
 

 A Network Set or Network Sets collection object.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVNetworkSet
</pre>
Returns all Network Sets defined on the appliance to standard output.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVNetworkSet "Production"
</pre>
Returns just the Production Network Set object to standard output.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> $myNetSets = Get-HPOVNetworkSet
</pre>
Returns the Get-HPOVNetworkSet query and stores it in the object $myNetSets


 <pre> -------------------------- EXAMPLE 4 --------------------------<p>
PS C:\> Get-HPOVNetworkSet -exportFile "c:\myApplianceConfig\Network-Sets.json"
</pre>
Returns the Get-HPOVNetworkSet query results to the file c:\myApplianceConfig\Network-Sets.json



### Related Links

* [New-HPOVNetworkSet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetworkSet)
* [Get-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)


***
<div align=right><a href="#Top">Top</a></div>

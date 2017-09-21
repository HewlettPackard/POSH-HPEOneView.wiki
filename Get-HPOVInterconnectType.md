<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Get-HPOVInterconnectType
<p>
Retrieve Interconnect Type resource(s).

### SYNTAX
<p>
<pre><code>Get-HPOVInterconnectType[ [-Name] &lt;String&gt;][ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Get-HPOVInterconnectType[ [-PartNumber] &lt;String&gt;][ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Retrieves a list of all Interconnect Types or just specific ones via a query if the name or partnumber parameters are provided.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
The name of the interconnect type model name to retrieve.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -PartNumber &lt;String&gt;<p>
The Part Number of an Interconnect Type to search for.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_

 



### Return Values

_**HPOneView.Networking.InterconnectType [System.Management.Automation.PSCustomObject]**_

 

Single Interconnect Type resource.


 _**System.Collections.ArrayList &lt;HPOneView.Networking.InterconnectType&gt;**_

 

Multiple Interconnect Type resources or formatted table dispalying basic Interconnect Type information.


 _**An Interconnect Type or collection of Interconnect Types.**_

 





### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Get-HPOVInterconnectType
</pre>
Returns all Interconnect Types available from all connected appliances to standard output.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
Get-HPOVInterconnect -name "HP VC FlexFabric 10Gb/24-Port Module"
</pre>
Returns just the 'HP VC FlexFabric 10Gb/24-Port Module' Interconnect Type object to standard output.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
Get-HPOVInterconnect -name "571956-B21"
</pre>
Returns just the partnumber '571956-B21' Interconnect Type object to standard output.



### Related Links

* [New-HPOVLogicalInterconnectGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLogicalInterconnectGroup)
* [Get-HPOVLogicalInterconnectGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnectGroup)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## Get-HPOVInterconnectType
<p>
Retrieve Interconnect Type resource(s).

### SYNTAX
<p>
<pre><code>Get-HPOVInterconnectType[ [-Name] &lt;String&gt;][ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Get-HPOVInterconnectType[ [-PartNumber] &lt;String&gt;][ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Retrieves a list of all Interconnect Types or just specific ones via a query if the name or partnumber parameters are provided.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
The name of the interconnect type model name to retrieve.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -PartNumber &lt;String&gt;<p>
The Part Number of an Interconnect Type to search for.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_

 



### Return Values

_**HPOneView.Networking.InterconnectType [System.Management.Automation.PSCustomObject]**_

 

Single Interconnect Type resource.


 _**System.Collections.ArrayList &lt;HPOneView.Networking.InterconnectType&gt;**_

 

Multiple Interconnect Type resources or formatted table dispalying basic Interconnect Type information.


 _**An Interconnect Type or collection of Interconnect Types.**_

 





### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVInterconnectType
</pre>
Returns all Interconnect Types available from all connected appliances to standard output.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVInterconnect -name "HP VC FlexFabric 10Gb/24-Port Module"
</pre>
Returns just the 'HP VC FlexFabric 10Gb/24-Port Module' Interconnect Type object to standard output.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> Get-HPOVInterconnect -name "571956-B21"
</pre>
Returns just the partnumber '571956-B21' Interconnect Type object to standard output.



### Related Links

* [New-HPOVLogicalInterconnectGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLogicalInterconnectGroup)
* [Get-HPOVLogicalInterconnectGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnectGroup)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## Get-HPOVInterconnectType
<p>
Retrieve Interconnect Type resource(s).

### SYNTAX
<p>
<pre><code>Get-HPOVInterconnectType [-Name] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt;[ [-list] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Get-HPOVInterconnectType [-PartNumber] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt;[ [-list] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Retrieves a list of all Interconnect Types or just specific ones via a query if the name or partnumber parameters are provided.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
The name of the interconnect type model name to retrieve.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -PartNumber &lt;String&gt;<p>
The Part Number of an Interconnect Type to search for.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -list &lt;SwitchParameter&gt;<p>
Display Interconnect Types in a table list format, showing Name, Part Number and Minimum Firmwmare Required.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_

 


### Return Values

_**HPOneView.Networking.InterconnectType [System.Management.Automation.PSCustomObject]**_

 

Single Interconnect Type resource.


 _**System.Collections.ArrayList &lt;HPOneView.Networking.InterconnectType&gt;**_

 

Multiple Interconnect Type resources or formatted table dispalying basic Interconnect Type information.


 _**An Interconnect Type or collection of Interconnect Types.**_

 


 An Interconnect Type or collection of Interconnect Types.




### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVInterconnectType
</pre>
Returns all Interconnect Types available from all connected appliances to standard output.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVInterconnect -name "HP VC FlexFabric 10Gb/24-Port Module"
</pre>
Returns just the 'HP VC FlexFabric 10Gb/24-Port Module' Interconnect Type object to standard output.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> Get-HPOVInterconnect -name "571956-B21"
</pre>
Returns just the partnumber '571956-B21' Interconnect Type object to standard output.



### Related Links

* [New-HPOVLogicalInterconnectGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLogicalInterconnectGroup)
* [Get-HPOVLogicalInterconnectGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnectGroup)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

## Get-HPOVInterconnectType
<p>
Retrieve Interconnect Type resource(s).

### SYNTAX
<p>
<pre><code>Get-HPOVInterconnectType[ [-name] &lt;name&gt;][ [-list] &lt;list&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Get-HPOVInterconnectType [-partNumber] &lt;partNumber&gt;[ [-list] &lt;list&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Retrieves a list of all Interconnect Types or just specific ones via a query if the name or partnumber parameters are provided.


### Parameters

-name &lt;name&gt;<p>
The name of the interconnect type model name to retrieve.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -partNumber &lt;partNumber&gt;<p>
The Part Number of an Interconnect Type to search for.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -list &lt;list&gt;<p>
Display Interconnect Types in a table list format, showing Name, Part Number and Minimum Firmwmare Required.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**System.Management.Automation.PSCustomObject**_
 
Single Interconnect Type resource.

 _**System.Array**_
 
Multiple Interconnect Type resources or formatted table dispalying basic Interconnect Type information.

 _**An Interconnect Type or collection of Interconnect Types.**_
 

 An Interconnect Type or collection of Interconnect Types.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVInterconnectType
</pre>
Returns all Interconnect Types available by the appliance to standard output.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVInterconnect -name "HP VC FlexFabric 10Gb/24-Port Module"
</pre>
Returns just the 'HP VC FlexFabric 10Gb/24-Port Module' Interconnect Type object to standard output.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> Get-HPOVInterconnect -name "571956-B21"
</pre>
Returns just the partnumber '571956-B21' Interconnect Type object to standard output.



### Related Links

* [New-HPOVLogicalInterconnectGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLogicalInterconnectGroup)
* [Get-HPOVLogicalInterconnectGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalInterconnectGroup)


***
<div align=right><a href="#Top">Top</a></div>

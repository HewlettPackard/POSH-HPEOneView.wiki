<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
<a name="2.00"></a>
### <u>HPE OneView 2.00 Library</u>
<p>
## Search-HPOVIndex
<p>
Search the resource index.
### SYNTAX
<p>
<pre><code>Search-HPOVIndex [-search] &lt;String&gt; [-category] &lt;String&gt; [-count] &lt;Int32&gt; [-start] &lt;Int32&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
Search the resource index for any objects that match the specified search string or category

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>4</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -category &lt;String&gt;<p>
The resource category to be matched, if specified.  Valid resource categories are:

* domains
* users
* racks
* enclosure-groups
* enclosures
* uplink-sets
* logical-interconnect-groups
* logical-interconnects
* interconnect-types
* interconnects
* networks
* firmware-drivers
* server-hardware-types
* server-hardware
* server-profiles
* alerts
* storage-volumes
* storage-systems

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -count &lt;Int32&gt;<p>
The maximum number of resource index entries to be returned.  Defaults to 50.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td>50</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -search &lt;String&gt;<p>
The search query, text to be found in the index.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -start &lt;Int32&gt;<p>
The index of the first resource index to be returned, defaults to 0.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_
<p> <p>### Return Values

_**HPOneView.Appliance.IndexResource [System.Management.Automation.PSCustomObject]**_
<p> The matching index entry.
<p> _**System.Array**_
<p> The matching index entries.
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Search-HPOVIndex "Profile1"
</pre><p>
Return all the index entries which include this string.

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Search-HPOVIndex -categoyy uplink-sets
</pre><p>
Search for all Uplink Set resources.

### Related Links

* [Search-HPOVAssociations] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Search-HPOVAssociations)

<div align=right><a href="#Top">Top</a></div>

<a name="1.20"></a>
### <u>HPE OneView 1.20 Library</u>
<p>
## Search-HPOVIndex
<p>
Search the resource index.
### SYNTAX
<p>
<pre><code>Search-HPOVIndex[ [-search] &lt;search&gt;][ [-category] &lt;category&gt;][ [-count] &lt;count&gt;][ [-start] &lt;start&gt;] [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
Search the resource index for any objects that match the specified search string or category

### Parameters

-search &lt;search&gt;<p>
The search query, text to be found in the index.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -category &lt;category&gt;<p>
The resource category to be matched, if specified.  Valid resource categories are:

    • domains
    • users
    • racks
    • enclosure-groups
    • enclosures
    • uplink-sets
    • logical-interconnect-groups
    • logical-interconnects
    • interconnect-types
    • interconnects
    • networks
    • firmware-drivers
    • server-hardware-types
    • server-hardware
    • server-profiles
    • alerts
    • storage-volumes
    • storage-systems

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -count &lt;count&gt;<p>
The maximum number of resource index entries to be returned.  Defaults to 50.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td>50</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -start &lt;start&gt;<p>
The index of the first resource index to be returned, defaults to 0.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>4</td></tr><tr><td>Default value</td><td>0</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
<p> <p>### Return Values

_**System.Array**_
<p> The matching index entries.
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Search-HPOVIndex "Profile1"
</pre><p>
Return all the index entries which include this string.

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Search-HPOVIndex -categroy uplink-sets
</pre><p>
Search for all Uplink Set resources.

### Related Links

* [Search-HPOVAssociations] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Search-HPOVAssociations)

<div align=right><a href="#Top">Top</a></div>


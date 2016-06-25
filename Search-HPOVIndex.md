<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Search-HPOVIndex

#### SYNOPSIS

Search the resource index.

#### SYNTAX

<pre><code> Search-HPOVIndex [[-search] &lt;String&gt;] [[-category] &lt;String&gt;] [[-count] &lt;Int32&gt;] [[-start] &lt;Int32&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Search the resource index for any objects that match the specified search string or category

#### PARAMETERS


`-search [<String>]`

	The search query, text to be found in the index. 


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


`-category [<String>]`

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


`-count [<Int32>]`

	The maximum number of resource index entries to be returned.  Defaults to 50. 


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
<td>50 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-start [<Int32>]`

	The index of the first resource index to be returned, defaults to 0. 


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
<td>0 </td></tr>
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
<td>5</td></tr>
<tr>
<td>Default value</td>
<td>(${Global:ConnectedSessions} | ? Default) </td></tr>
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
_**HPOneView.Appliance.IndexResource [System.Management.Automation.PSCustomObject]**_
 <p> The matching index entry.
 <p> _**System.Array**_
 <p> The matching index entries.
 <p>
#### RELATED LINKS

* [Search-HPOVAssociations] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Search-HPOVAssociations)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Search-HPOVIndex "Profile1"

</pre>
Return all the index entries which include this string.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Search-HPOVIndex -categoyy uplink-sets

</pre>
Search for all Uplink Set resources.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Search-HPOVIndex

#### SYNOPSIS

Search the resource index.

#### SYNTAX

<pre><code> Search-HPOVIndex [[-search] &lt;String&gt;] [[-category] &lt;String&gt;] [[-count] &lt;Int32&gt;] [[-start] &lt;Int32&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Search the resource index for any objects that match the specified search string or category

#### PARAMETERS


`-search [<String>]`

	The search query, text to be found in the index. 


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


`-category [<String>]`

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


`-count [<Int32>]`

	The maximum number of resource index entries to be returned.  Defaults to 50. 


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
<td>50 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-start [<Int32>]`

	The index of the first resource index to be returned, defaults to 0. 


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
<td>0 </td></tr>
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
_**System.Array**_
 <p> The matching index entries.
 <p>
#### RELATED LINKS

* [Search-HPOVAssociations] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Search-HPOVAssociations)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Search-HPOVIndex "Profile1"

</pre>
Return all the index entries which include this string.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Search-HPOVIndex -categroy uplink-sets

</pre>
Search for all Uplink Set resources.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Search-HPOVIndex

#### SYNOPSIS

Search the resource index.

#### SYNTAX

<pre><code> Search-HPOVIndex [[-search] &lt;String&gt;] [[-category] &lt;String&gt;] [[-count] &lt;Int32&gt;] [[-start] &lt;Int32&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Search the resource index for any objects that match the specified search string or category

#### PARAMETERS


`-search [<String>]`

	The search query, text to be found in the index. 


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


`-category [<String>]`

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


`-count [<Int32>]`

	The maximum number of resource index entries to be returned.  Defaults to 50. 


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
<td>50 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-start [<Int32>]`

	The index of the first resource index to be returned, defaults to 0. 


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
<td>0 </td></tr>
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
_**System.Array**_
 <p> The matching index entries.
 <p>
#### RELATED LINKS

* [Search-HPOVAssociations] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Search-HPOVAssociations)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Search-HPOVIndex "Profile1"

</pre>
Return all the index entries which include this string.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Search-HPOVIndex -categroy uplink-sets

</pre>
Search for all Uplink Set resources.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Search-HPOVAssociations

#### SYNOPSIS

Search the association index.

#### SYNTAX

<pre><code> Search-HPOVAssociations [[-AssociationName] &lt;String&gt;] [[-Parent] &lt;Object&gt;] [[-Child] &lt;Object&gt;] [[-Count] &lt;Int32&gt;] [[-Start] &lt;Int32&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Search the association index for any associations that match the specified name or uri.

#### PARAMETERS


`-AssociationName [<String>]`

	The association name to be matched, if specified.  Valid association names are  

  
 * BLADE_TO_PROFILE 
 * PROFILE_TO_SERVER_HARDWARE_TYPE 
 * RACK_TO_PHYSICAL_DEVICE 
 * BLADE_TO_INTERCONNECT 
 * ENCLOSURE_GROUP_TO_ENCLOSURE 
 * ENCLOSURE_GROUP_TO_LOGICAL_INTERCONNECT_GROUP 
 * ENCLOSURE_TO_BLADE 
 * ENCLOSURE_TO_SWITCH 
 * LOGICAL_SWITCH_TO_LOGICAL_UPLINK 
 * SWITCH_TO_LOGICAL_SWITCH 
 * SERVER_PROFILES_TO_FC_NETWORKS 
 * SERVER_PROFILES_TO_NETWORKS 
 * STORAGE_SYSTEM_TO_STORAGE_POOL 
 * FC_NETWORK_TO_STORAGE_SYSTEM 
 * STORAGE_POOL_TO_VOLUME 
 * STORAGE_POOL_TO_VOLUME_TEMPLATE 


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


`-Parent [<Object>]`

	The object which is the start of an association.  E.g. Server Profile 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Child [<Object>]`

	The object which is the end of an association. E.g. Storage Volume attached to a Server Profile 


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


`-Count [<Int32>]`

	The maximum number of association index entries to be returned.  Defaults to 50. 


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
<td>50 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Start [<Int32>]`

	The index of the first association index to be returned, defaults to 0. 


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
<td>0 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ApplianceConnection [<Object>]`

	Aliases [-Appliance] 

  
 Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used. 
  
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
<td>true (ByPropertyName)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> An Appliance Resource Object, e.g. Get-HPOVServerProfile
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Single association index entry.
 <p> _**System.Collections.ArrayList**_
 <p> Multiple association index entries.
 
 The matching index entries
 <p>
#### RELATED LINKS

* [Search-HPOVIndex] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Search-HPOVIndex)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Search-HPOVAssociations

</pre>
Return all Index Resource Associations available on the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVServerProfile 'My Server Profile1' | Search-HPOVAssociations

</pre>
Return resource associations from the 'My Server Profile1' Server Profile object.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Search-HPOVAssociations

#### SYNOPSIS

Search the association index.

#### SYNTAX

<pre><code> Search-HPOVAssociations [[-associationName] &lt;String&gt;] [[-startObjUri] &lt;String&gt;] [[-endObjUri] &lt;String&gt;] [[-count] &lt;Int32&gt;] [[-start] &lt;Int32&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Search the association index for any associations that match the specified name or uri.

#### PARAMETERS


`-associationName [<String>]`

	The association name to be matched, if specified.  Valid association names are  

  
 * BLADE_TO_PROFILE 
 * PROFILE_TO_SERVER_HARDWARE_TYPE 
 * RACK_TO_PHYSICAL_DEVICE 
 * BLADE_TO_INTERCONNECT 
 * ENCLOSURE_GROUP_TO_ENCLOSURE 
 * ENCLOSURE_GROUP_TO_LOGICAL_INTERCONNECT_GROUP 
 * ENCLOSURE_TO_BLADE 
 * ENCLOSURE_TO_SWITCH 
 * LOGICAL_SWITCH_TO_LOGICAL_UPLINK 
 * SWITCH_TO_LOGICAL_SWITCH 
 * SERVER_PROFILES_TO_FC_NETWORKS 
 * SERVER_PROFILES_TO_NETWORKS 
 * STORAGE_SYSTEM_TO_STORAGE_POOL 
 * FC_NETWORK_TO_STORAGE_SYSTEM 
 * STORAGE_POOL_TO_VOLUME 
 * STORAGE_POOL_TO_VOLUME_TEMPLATE 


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


`-startObjUri [<String>]`

	The uri of an object which is the start of an association 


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


`-endObjUri [<String>]`

	The uri of an object which is the end of an association 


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


`-count [<Int32>]`

	The maximum number of association index entries to be returned.  Defaults to 50. 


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
<td>50 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-start [<Int32>]`

	The index of the first association index to be returned, defaults to 0. 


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
_**System.Management.Automation.PSCustomObject**_
 <p>     Single association index entry.
 <p> _**System.Array**_
 <p>     Multiple association index entries.
 
 The matching index entries
 <p>
#### RELATED LINKS

* [Search-HPOVIndex] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Search-HPOVIndex)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Search-HPOVAssociations BLADE_TO_PROFILE -endObjUri /rest/server-profiles/1ab4c031-a631-4288-9e7d-3cfca24d30cf

</pre>
Return any BLADE_TO_PROFILE associations that have an end object with the specified uri

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Search-HPOVAssociations

#### SYNOPSIS

Search the association index.

#### SYNTAX

<pre><code> Search-HPOVAssociations [[-associationName] &lt;String&gt;] [[-startObjUri] &lt;String&gt;] [[-endObjUri] &lt;String&gt;] [[-count] &lt;Int32&gt;] [[-start] &lt;Int32&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Search the association index for any associations that match the specified name or uri.

#### PARAMETERS


`-associationName [<String>]`

	The association name to be matched, if specified.  Valid association names are  

  
 * BLADE_TO_PROFILE 
 * PROFILE_TO_SERVER_HARDWARE_TYPE 
 * RACK_TO_PHYSICAL_DEVICE 
 * BLADE_TO_INTERCONNECT 
 * ENCLOSURE_GROUP_TO_ENCLOSURE 
 * ENCLOSURE_GROUP_TO_LOGICAL_INTERCONNECT_GROUP 
 * ENCLOSURE_TO_BLADE 
 * ENCLOSURE_TO_SWITCH 
 * LOGICAL_SWITCH_TO_LOGICAL_UPLINK 
 * SWITCH_TO_LOGICAL_SWITCH 
 * SERVER_PROFILES_TO_FC_NETWORKS 
 * SERVER_PROFILES_TO_NETWORKS 
 * STORAGE_SYSTEM_TO_STORAGE_POOL 
 * FC_NETWORK_TO_STORAGE_SYSTEM 
 * STORAGE_POOL_TO_VOLUME 
 * STORAGE_POOL_TO_VOLUME_TEMPLATE 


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


`-startObjUri [<String>]`

	The uri of an object which is the start of an association 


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


`-endObjUri [<String>]`

	The uri of an object which is the end of an association 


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


`-count [<Int32>]`

	The maximum number of association index entries to be returned.  Defaults to 50. 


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
<td>50 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-start [<Int32>]`

	The index of the first association index to be returned, defaults to 0. 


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
_**System.Management.Automation.PSCustomObject**_
 <p>     Single association index entry.
 <p> _**System.Array**_
 <p>     Multiple association index entries.
 
 The matching index entries
 <p>
#### RELATED LINKS

* [Search-HPOVIndex] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Search-HPOVIndex)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Search-HPOVAssociations BLADE_TO_PROFILE -endObjUri /rest/server-profiles/1ab4c031-a631-4288-9e7d-3cfca24d30cf

</pre>
Return any BLADE_TO_PROFILE associations that have an end object with the specified uri

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVUplinkSet

#### SYNOPSIS

Retreive Uplink Set resource(s).

#### SYNTAX

<pre><code> Get-HPOVUplinkSet [[-Name] &lt;String&gt;] [[-LogicalInterconnect] &lt;Object&gt;] [[-Report] &lt;SwitchParameter&gt;] [[-ApplianceConnection] &lt;Array&gt;] [[-exportFile] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVUplinkSet [[-LogicalInterconnect] &lt;Object&gt;] [[-Type] &lt;String&gt;] [[-Report] &lt;SwitchParameter&gt;] [[-ApplianceConnection] &lt;Array&gt;] [[-exportFile] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will retrieve the list of all Uplink Sets or specific by the name.  The Cmdlet will only display provisioned Uplink Sets that are members of a Logical Interconnect resource.  To view Uplink Sets of a Logical Interconnect Group, use the Get-HPOVLogicalInterconnectGroup Cmdlet.

#### PARAMETERS


`-Name [<String>]`

	Name of Uplink Set 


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


`-LogicalInterconnect [<Object>]`

	Aliases [-LiName] 

 Name of the Logical Interconnect to show associated Uplink Set. 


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


`-Type [<String>]`

	Specify the Uplink Set Type to display.  Will display all Uplink Sets of the type provided.  Allowed values: 

  
 * Ethernet 
 * FibreChannel 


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


`-Report [<SwitchParameter>]`

	Generate a report of the defined Uplink Sets.  Includes Uplink Set type, networks, redundancy report, and assigned uplink ports. 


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


`-ApplianceConnection [<Array>]`

	Aliases [-Appliance] 

  
 Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used. 
  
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
<td>${Global:ConnectedSessions} </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByPropertyName)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-exportFile [<String>]`

	Export the found Uplink Set resource objects to JSON files in the specified directory. 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**HPOneView.Networking.LogicalInterconnect [System.Management.Automation.PSCustomObject]**_
 <p> <p>

#### OUTPUTS
_**HPOneView.Networking.UplinkSet [System.Management.Automation.PSCustomObject]**_
 <p> Single Uplink Set
 <p> _**System.Collections.ArrayList <HPOneView.Networking.UplinkSet>**_
 <p> Multiple Uplink Sets
 <p> _**Collection of Uplink Sets**_
 <p> <p>
#### RELATED LINKS

* [New-HPOVUplinkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVUplinkSet)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $UplinkSets = Get-HPOVUplinkSet

</pre>
Get list of all Uplink Sets.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVUplinkSet -name "Production Networks"

</pre>
Get the 'Production Networks' Uplink Set(s).
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVUplinkSet -name "Production Networks" -report

</pre>
Get the 'Production Networks' Uplink Set(s), and generate a report.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVUplinkSet -name "Production Networks" -liname "Encl1-LI" -report

</pre>
Get the 'Production Networks' Uplink Set that is associated with 'Encl1-LI' Logical Interconnect and generate a report.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVUplinkSet

#### SYNOPSIS

Retreive Uplink Set resource(s).

#### SYNTAX

<pre><code> Get-HPOVUplinkSet [[-Name] &lt;String&gt;] [[-LogicalInterconnect] &lt;Object&gt;] [[-Report] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVUplinkSet [[-LogicalInterconnect] &lt;Object&gt;] [[-Type] &lt;String&gt;] [[-Report] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will retrieve the list of all Uplink Sets or specific by the name.  The cmdlet will only display provisioned Uplink Sets that are members of a Logical Interconnect resource.  To view Uplink Sets of a Logical Interconnect Group, use the Get-HPOVLogicalInterconnectGroup CMDLET.

#### PARAMETERS


`-Name [<String>]`

	Name of Uplink Set 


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


`-LogicalInterconnect [<Object>]`

	Aliases [-LiName] 

    Name of the Logical Interconnect to show associated Uplink Set. 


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


`-Type [<String>]`

	Specify the Uplink Set Type to display.  Will display all Uplink Sets of the type provided.  Allowed values: 

  
 * Ethernet 
 * FibreChannel 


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


`-Report [<SwitchParameter>]`

	Generate a report of the defined Uplink Sets.  Includes Uplink Set type, networks, redundancy report, and assigned uplink ports. 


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
_**System.Management.Automation.PSCustomObject**_
 <p> Logical Interconnect Resources from Get-HPOVLogicalInterconnect
 <p>

#### OUTPUTS
_**HPOneView.Networking.LogicalInterconnect.UplinkSet.Ethernet [System.Management.Automation.PSCustomObject]**_
 <p>    Single Ethernet Uplink Set Object
 <p> _**HPOneView.Networking.LogicalInterconnect.UplinkSet.FibreChannel [System.Management.Automation.PSCustomObject]**_
 <p>    Single FibreChannel Uplink Set Object
 <p> _**System.Collections.ArrayList**_
 <p>    Multiple Uplink Set Objectss
 <p> _**Collection of Uplink Sets**_
 <p> <p>
#### RELATED LINKS

* [New-HPOVUplinkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVUplinkSet)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $UplinkSets = Get-HPOVUplinkSet

</pre>
Get list of all Uplink Sets.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVUplinkSet -name "Production Networks"

</pre>
Get the 'Production Networks' Uplink Set(s).
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVUplinkSet -name "Production Networks" -report

</pre>
Get the 'Production Networks' Uplink Set(s), and generate a report.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVUplinkSet -name "Production Networks" -liname "Encl1-LI" -report

</pre>
Get the 'Production Networks' Uplink Set that is associated with 'Encl1-LI' Logical Interconnect and generate a report.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVUplinkSet

#### SYNOPSIS

Retreive Uplink Set resource(s).

#### SYNTAX

<pre><code> Get-HPOVUplinkSet [[-name] &lt;String&gt;] [[-liName] &lt;String&gt;] [[-report] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVUplinkSet [[-liName] &lt;String&gt;] [[-type] &lt;String&gt;] [[-report] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will retrieve the list of all Uplink Sets or specific by the name.  The cmdlet will only display provisioned Uplink Sets that are members of a Logical Interconnect resource.  To view Uplink Sets of a Logical Interconnect Group, use the Get-HPOVLogicalInterconnectGroup CMDLET.

#### PARAMETERS


`-name [<String>]`

	Name of Uplink Set 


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


`-liName [<String>]`

	Name of the Logical Interconnect to show associated Uplink Set. 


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


`-type [<String>]`

	Specify the Uplink Set Type to display.  Will display all Uplink Sets of the type provided.  Allowed values: 

  
 * Ethernet 
 * FibreChannel 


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


`-report [<SwitchParameter>]`

	Generate a report of the defined Uplink Sets.  Includes Uplink Set type, networks, redundancy report, and assigned uplink ports. 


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
 <p> Single Uplink Set
 <p> _**System.Array**_
 <p> Multiple Uplink Sets
 <p> _**Collection of Uplink Sets**_
 <p> <p>
#### RELATED LINKS

* [New-HPOVUplinkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVUplinkSet)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $UplinkSets = Get-HPOVUplinkSet

</pre>
Get list of all Uplink Sets.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVUplinkSet -name "Production Networks"

</pre>
Get the 'Production Networks' Uplink Set(s).
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVUplinkSet -name "Production Networks" -report

</pre>
Get the 'Production Networks' Uplink Set(s), and generate a report.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVUplinkSet -name "Production Networks" -liname "Encl1-LI" -report

</pre>
Get the 'Production Networks' Uplink Set that is associated with 'Encl1-LI' Logical Interconnect and generate a report.

            
            

***
<div align=right><a href="#Top">Top</a></div>



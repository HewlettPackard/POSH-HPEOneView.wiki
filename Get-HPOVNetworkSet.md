<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVNetworkSet

#### SYNOPSIS

Retrieve Network Set resource(s).

#### SYNTAX

<pre><code> Get-HPOVNetworkSet [[-Name] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVNetworkSet [[-Name] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;] [[-ExportFile] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Retrieves a list of all Network Sets or just specific Networks Sets via a query if the name parameter is provided.  The Network Set output can be sent to a file using the exportFile parameter.

#### PARAMETERS


`-Name [<String>]`

	The name of the Network Set to retrieve. 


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


`-ExportFile [<String>]`

	Aliases [-x, -export] 

  
 The full path and file name to export the contents retrieved from the call to Get-HPOVNetworkSet. 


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
_**None.  You cannot pipe objects to this Cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Single Network Set
 <p> _**System.Array**_
 <p> Multiple Network Sets
 <p>
#### RELATED LINKS

* [New-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetworkSet) 
* [Get-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVNetworkSet

</pre>
Returns all Network Sets defined on the appliance to standard output.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVNetworkSet "Production"

</pre>
Returns just the Production Network Set object to standard output.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $myNetSets = Get-HPOVNetworkSet

</pre>
Returns the Get-HPOVNetworkSet query and stores it in the object $myNetSets
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVNetworkSet -exportFile "c:\myApplianceConfig\Network-Sets.json"

</pre>
Returns the Get-HPOVNetworkSet query results to the file c:\myApplianceConfig\Network-Sets.json

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVNetworkSet

#### SYNOPSIS

Retrieve Network Set resource(s).

#### SYNTAX

<pre><code> Get-HPOVNetworkSet [[-name] &lt;String&gt;] [[-List] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVNetworkSet [[-name] &lt;String&gt;] [[-exportFile] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Retrieves a list of all Network Sets or just specific Networks Sets via a query if the name
parameter is provided.  The Network Set output can be sent to a file using the exportFile parameter.

#### PARAMETERS


`-name [<String>]`

	The name of the Network Set to retrieve. 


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


`-List [<SwitchParameter>]`

	Display Network Set information in a formatted table. 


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


`-exportFile [<String>]`

	Aliases [-x, -export] 

 The full path and file name to export the contents retrieved from the call to Get-HPOVNetworkSet. 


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
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p>       Single Network Set
 <p> _**System.Array**_
 <p> Multiple Network Sets
 <p> _**A Network Set or Network Sets collection object.**_
 <p> <p>
#### RELATED LINKS

* [New-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetworkSet) 
* [Get-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVNetworkSet

</pre>
Returns all Network Sets defined on the appliance to standard output.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVNetworkSet "Production"

</pre>
Returns just the Production Network Set object to standard output.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $myNetSets = Get-HPOVNetworkSet

</pre>
Returns the Get-HPOVNetworkSet query and stores it in the object $myNetSets
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVNetworkSet -exportFile "c:\myApplianceConfig\Network-Sets.json"

</pre>
Returns the Get-HPOVNetworkSet query results to the file c:\myApplianceConfig\Network-Sets.json

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVNetworkSet

#### SYNOPSIS

Retrieve Network Set resource(s).

#### SYNTAX

<pre><code> Get-HPOVNetworkSet [[-name] &lt;String&gt;] [[-List] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVNetworkSet [[-name] &lt;String&gt;] [[-exportFile] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Retrieves a list of all Network Sets or just specific Networks Sets via a query if the name parameter is provided.  The Network Set output can be sent to a file using the exportFile parameter.

#### PARAMETERS


`-name [<String>]`

	The name of the Network Set to retrieve. 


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


`-List [<SwitchParameter>]`

	Display Network Set information in a formatted table. 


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


`-exportFile [<String>]`

	Aliases [-x, -export] 

 The full path and file name to export the contents retrieved from the call to Get-HPOVNetworkSet. 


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
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Single Network Set
 <p> _**System.Array**_
 <p> Multiple Network Sets
 <p> _**A Network Set or Network Sets collection object.**_
 <p> <p>
#### RELATED LINKS

* [New-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetworkSet) 
* [Get-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVNetworkSet

</pre>
Returns all Network Sets defined on the appliance to standard output.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVNetworkSet "Production"

</pre>
Returns just the Production Network Set object to standard output.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $myNetSets = Get-HPOVNetworkSet

</pre>
Returns the Get-HPOVNetworkSet query and stores it in the object $myNetSets
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVNetworkSet -exportFile "c:\myApplianceConfig\Network-Sets.json"

</pre>
Returns the Get-HPOVNetworkSet query results to the file c:\myApplianceConfig\Network-Sets.json

            
            

***
<div align=right><a href="#Top">Top</a></div>



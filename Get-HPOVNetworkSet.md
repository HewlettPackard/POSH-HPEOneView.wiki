<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Get-HPOVNetworkSet

#### SYNOPSIS

Retrieve Network Set resource(s).

#### SYNTAX
<pre><code>
Get-HPOVNetworkSet [[-name] &lt;String&gt;] [[-List] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]
</code></pre> <pre><code>
Get-HPOVNetworkSet [[-name] &lt;String&gt;] [[-exportFile] &lt;String&gt;] [&lt;CommonParameters&gt;]
</code></pre>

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

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

          Single Network Set

    
 
_System.Array_

    Multiple Network Sets

    
 
_A Network Set or Network Sets collection object._
#### RELATED LINKS

* [New-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVNetworkSet) 
* [Get-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVNetwork)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVNetworkSet

</pre></code>
Returns all Network Sets defined on the appliance to standard output.
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVNetworkSet "Production"

</pre></code>
Returns just the Production Network Set object to standard output.
 
<pre><code>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $myNetSets = Get-HPOVNetworkSet

</pre></code>
Returns the Get-HPOVNetworkSet query and stores it in the object $myNetSets
 
<pre><code>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVNetworkSet -exportFile "c:\myApplianceConfig\Network-Sets.json"

</pre></code>
Returns the Get-HPOVNetworkSet query results to the file c:\myApplianceConfig\Network-Sets.json

            
            
***
<div align=right><a href="#Top">Top</a></div>


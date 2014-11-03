<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Get-HPOVInterconnectType

#### SYNOPSIS

Retrieve Interconnect Type resource(s).

#### SYNTAX
<pre><code>
Get-HPOVInterconnectType [[-name] &lt;String&gt;] [[-list] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]
</code></pre> <pre><code>
Get-HPOVInterconnectType [-partNumber] &lt;String&gt; [[-list] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]
</code></pre>

#### DESCRIPTION
Retrieves a list of all Interconnect Types or just specific ones via a query if the name or partnumber parameters are provided.

#### PARAMETERS
`-name [<String>]`

The name of the interconnect type model name to retrieve. 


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

 `-partNumber <String>`

The Part Number of an Interconnect Type to search for. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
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

 `-list [<SwitchParameter>]`

Display Interconnect Types in a table list format, showing Name, Part Number and Minimum Firmwmare Required. 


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

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

    Single Interconnect Type resource.

    
 
_System.Array_

    Multiple Interconnect Type resources or formatted table dispalying basic Interconnect Type information.

    
 
_An Interconnect Type or collection of Interconnect Types._
#### RELATED LINKS

* [New-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLogicalInterconnectGroup) 
* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLogicalInterconnectGroup)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVInterconnectType

</pre></code>
Returns all Interconnect Types available by the appliance to standard output.
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVInterconnect -name "HP VC FlexFabric 10Gb/24-Port Module"

</pre></code>
Returns just the 'HP VC FlexFabric 10Gb/24-Port Module' Interconnect Type object to standard output.
 
<pre><code>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVInterconnect -name "571956-B21"

</pre></code>
Returns just the partnumber '571956-B21' Interconnect Type object to standard output.

            
            
***
<div align=right><a href="#Top">Top</a></div>


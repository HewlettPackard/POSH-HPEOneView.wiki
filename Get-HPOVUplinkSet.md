<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Get-HPOVUplinkSet

#### SYNOPSIS

Retreive Uplink Set resource(s).

#### SYNTAX
<pre><code>
Get-HPOVUplinkSet [[-name] &lt;String&gt;] [[-liName] &lt;String&gt;] [[-report] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]
</code></pre> <pre><code>
Get-HPOVUplinkSet [[-liName] &lt;String&gt;] [[-type] &lt;String&gt;] [[-report] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]
</code></pre>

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

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

          Single Uplink Set

    
 
_System.Array_

          Multiple Uplink Sets

    
 
_Collection of Uplink Sets_
#### RELATED LINKS

* [New-HPOVUplinkSet] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVUplinkSet)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $UplinkSets = Get-HPOVUplinkSet

</pre></code>
Get list of all Uplink Sets.
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVUplinkSet -name "Production Networks"

</pre></code>
Get the 'Production Networks' Uplink Set(s).
 
<pre><code>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVUplinkSet -name "Production Networks" -report

</pre></code>
Get the 'Production Networks' Uplink Set(s), and generate a report.
 
<pre><code>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVUplinkSet -name "Production Networks" -liname "Encl1-LI" -report

</pre></code>
Get the 'Production Networks' Uplink Set that is associated with 'Encl1-LI' Logical Interconnect and generate a report.

            
            
***
<div align=right><a href="#Top">Top</a></div>


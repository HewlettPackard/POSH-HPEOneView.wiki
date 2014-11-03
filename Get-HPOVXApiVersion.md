<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Get-HPOVXApiVersion

#### SYNOPSIS

Get appliance API version

#### SYNTAX
<pre><code>
Get-HPOVXApiVersion [[-appliance] &lt;String&gt;] [&lt;CommonParameters&gt;]
</code></pre>

#### DESCRIPTION
Returns the API versions supported by the appliance.  You do not need to authenticate, or call Connect-HPOVMgmt, to an appliance in order to retrieve the supported REST API Versions by the appliance.

#### PARAMETERS
`-appliance [<String>]`

Optional:  The hostname or IP Address of the appliance.  If you do not authenticate to the appliance with Connect-HPOVMgmt, this parameter is required. 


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

 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

    The current and minimum supported API versions on the appliance.

    

#### RELATED LINKS

* [Connect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/Connect-HPOVMgmt) 
* [Get-HPOVEulaStatus] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVEulaStatus)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> (Get-HPOVXApiVersion myAppliance.acme.com).minimumversion

</pre></code>
This example retrieves the minimum XApi version supported by the appliance.  An existing connection is not needed since the appliance name is provided.
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> (Get-HPOVXApiVersion).minimumversion

</pre></code>
This example retrieves the minimum XApi version supported by the appliance and requires that a connection has been established by using Connect-HPOVMgmt.

            
            
***
<div align=right><a href="#Top">Top</a></div>


<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Get-HPOVSnmpReadCommunity

#### SYNOPSIS

GRetrieve Appliance SNMP Read Community.

#### SYNTAX
<pre><code>
Get-HPOVSnmpReadCommunity [&lt;CommonParameters&gt;]
</code></pre>

#### DESCRIPTION
Get the configured appliance SNMP Read Community string.

#### PARAMETERS
`- <>`

 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td></td></tr>
<tr>
<td>Position?</td>
<td></td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td></td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td></td></tr></tbody></table>

 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

    The SNMP Read Community.

    

#### RELATED LINKS

* [Set-HPOVSnmpReadCommunity] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVSnmpReadCommunity)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVSnmpReadCommunity

</pre></code>
Retrieve the SNMP Read Community string the appliance is configured to use.

            
            
***
<div align=right><a href="#Top">Top</a></div>


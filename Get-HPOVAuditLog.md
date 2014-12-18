
<a name="top"></a>

#### <a href="#110">Library Version 1.10</a>
#### <a href="#120">Library Version 1.20</a>

<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVAuditLog

#### SYNOPSIS

Download appliance audit log.

#### SYNTAX

<pre><code>Get-HPOVAuditLog [[-Location] &lt;String&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Use this cmdlet to download the on appliance audit log.

#### PARAMETERS

`-Location [<String>]`

OPTIONAL. The full path to where the audit log will be saved to.  If omitted, current directory location will be used. 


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
<td>(get-location).Path </td></tr>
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

_The generated audit log File_

#### RELATED LINKS


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVAuditLog c:\temp

</pre>
Save the Appliance bacaudit log to C:\Temp

            
            
***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVAuditLog

#### SYNOPSIS

Download appliance audit log.

#### SYNTAX

<pre><code>Get-HPOVAuditLog [[-Location] &lt;String&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Use this cmdlet to download the on appliance audit log.

#### PARAMETERS

`-Location [<String>]`

OPTIONAL. The full path to where the audit log will be saved to.  If omitted, current directory location will be used. 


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
<td>(get-location).Path </td></tr>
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

_The generated audit log File_

#### RELATED LINKS


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVAuditLog c:\temp

</pre>
Save the Appliance bacaudit log to C:\Temp

            
            
***
<div align=right><a href="#Top">Top</a></div>



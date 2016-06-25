<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVAuditLogArchive

#### SYNOPSIS

Download appliance audit log.

#### SYNTAX

<pre><code> Get-HPOVAuditLogArchive [[-Location] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVAuditLogArchive [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Use this Cmdlet to download the on appliance audit log.

#### PARAMETERS


`-Location [<String>]`

	The full path to where the audit log will be saved to.  If omitted, current directory location will be used. 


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
<td>(get-location).Path </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ApplianceConnection [<Object>]`

	One or more Appliance Connection Objects, Connection ID, or Connection Name.  If omitted, all connected appliances will be processed. 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this Cmdlet.**_
 <p> <p>

#### OUTPUTS
_**The generated audit log File**_
 <p> <p>
#### RELATED LINKS

* [Get-HPOVAuditLog] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAuditLog)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVAuditLog c:\temp

</pre>
Save the Appliance audit log to C:\Temp

            
            

***
<div align=right><a href="#Top">Top</a></div>



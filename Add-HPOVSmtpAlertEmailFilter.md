<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Add-HPOVSmtpAlertEmailFilter

#### SYNOPSIS

Add SMTP Email Alert Filter

#### SYNTAX

<pre><code> Add-HPOVSmtpAlertEmailFilter [-filter] &lt;String&gt; [-Emails] &lt;Array&gt; [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

SMTP Email Filters can be created using this Cmdlet.

#### PARAMETERS


`-filter <String>`

	Aliases [-query] 

  
 REST API filter specifying the resource category, URI, name, and severity.   
 	 
 Example:  CPU status:'warning' or status:'critical' 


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


`-Emails <Array>`

	Destination EMail address(es). 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None. You cannot pipe objects to this Cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> If successful, returns a resource.
 <p>
#### RELATED LINKS

* [Set-HPOVSMTPConfig] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSMTPConfig) 
* [Get-HPOVSMTPConfig] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSMTPConfig)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Add-HPOVSmtpAlertEmailFilter -query 'CPU status:warning or status:critical' -emails admin1@domain.com,admin2@domain.com

</pre>
Set SMTP Alert to notify when system CPU status is either 'warning' or 'critical', and email 2 addresses.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Add-HPOVSmtpAlertEmailFilter

#### SYNOPSIS

Add SMPT Email Alert Filter

#### SYNTAX

<pre><code> Add-HPOVSmtpAlertEmailFilter [-filter] &lt;String&gt; [-Emails] &lt;Array&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

SMTP Email Filters can be created using this CMDLET.

#### PARAMETERS


`-filter <String>`

	Aliases [-query] 

  
 REST API filter specifying the resource category, URI, name, and severity.  Example: 
  
 	CPU status:'warning' or status:'critical' 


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


`-Emails <Array>`

	Destination EMail address(es). 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None. You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> If successful, returns a resource.
 <p>
#### RELATED LINKS

* [Set-HPOVSMTPConfig] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSMTPConfig) 
* [Get-HPOVSMTPConfig] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSMTPConfig)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Add-HPOVSmtpAlertEmailFilter -query 'CPU status:warning or status:critical' -emails admin1@domain.com,admin2@domain.com

</pre>
Set SMTP Alert to notify when system CPU status is either 'warning' or 'critical', and email 2 addresses.

            
            

***
<div align=right><a href="#Top">Top</a></div>



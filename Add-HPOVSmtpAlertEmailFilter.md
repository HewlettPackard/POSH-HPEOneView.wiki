<a name="top"></a>
#### <a href="#2.00">Library Version 2.00</a>
#### <a href="#1.20">Library Version 1.20</a>
<a name="2.00"></a>
### <u>HPE OneView 2.00 Library</u>

## Add-HPOVSmtpAlertEmailFilter
<p>
Add SMTP Email Alert Filter

### SYNTAX
<p>
<pre><code>Add-HPOVSmtpAlertEmailFilter[ [-Filter] &lt;String&gt;] [-Emails] &lt;Array&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
SMTP Email Filters can be created using this Cmdlet.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Emails &lt;Array&gt;<p>
Destination EMail address(es).

<table><tbody><tr><td>Aliases</td><td>recipients</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Filter &lt;String&gt;<p>
Aliases [-query]

REST API filter specifying the resource category, URI, name, and severity.  
	
Example:  CPU status:'warning' or status:'critical'

<table><tbody><tr><td>Aliases</td><td>query</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None. You cannot pipe objects to this Cmdlet.**_
 


### Return Values

_**HPOneview.Appliace.TaskResource [System.Management.Automation.PSCustomObject]**_
 Returns Asynchronous task to monitor.


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Add-HPOVSmtpAlertEmailFilter -query 'CPU status:warning or status:critical' -emails admin1@domain.com,admin2@domain.com
</pre>
Set SMTP Alert to notify when system CPU status is either 'warning' or 'critical', and email 2 addresses.



### Related Links

* [Set-HPOVSMTPConfig] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSMTPConfig)
* [Get-HPOVSMTPConfig] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSMTPConfig)


***
<div align=right><a href="#Top">Top</a></div>

<a name="1.20"></a>
### <u>HPE OneView 1.20 Library</u>

## Add-HPOVSmtpAlertEmailFilter
<p>
Add SMPT Email Alert Filter

### SYNTAX
<p>
<pre><code>Add-HPOVSmtpAlertEmailFilter [-filter] &lt;filter&gt; [-Emails] &lt;Emails&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
SMTP Email Filters can be created using this CMDLET.


### Parameters

-filter &lt;filter&gt;<p>
Aliases [-query]

REST API filter specifying the resource category, URI, name, and severity.  Example:

	CPU status:'warning' or status:'critical'

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -Emails &lt;Emails&gt;<p>
Destination EMail address(es).

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None. You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**System.Management.Automation.PSCustomObject**_
 If successful, returns a resource.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Add-HPOVSmtpAlertEmailFilter -query 'CPU status:warning or status:critical' -emails admin1@domain.com,admin2@domain.com
</pre>
Set SMTP Alert to notify when system CPU status is either 'warning' or 'critical', and email 2 addresses.



### Related Links

* [Set-HPOVSMTPConfig] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSMTPConfig)
* [Get-HPOVSMTPConfig] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSMTPConfig)


***
<div align=right><a href="#Top">Top</a></div>


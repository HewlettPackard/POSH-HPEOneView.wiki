<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Get-HPOVSMTPConfig
<p>
Configure appliance SMTP Reporting settings.

### SYNTAX
<p>
<pre><code>Get-HPOVSMTPConfig[ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This cmdlet will retrieve the SMTP settings for the appliance.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None. You cannot pipe objects to this cmdlet.**_

 


### Return Values

_**System.Management.Automation.PSCustomObject**_

 

Returns SMTP Email Configurtion object from the specified appliance(s).



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Get-HPOVSMTPConfig
</pre>
Get SMTP Email Alert configuration from the default appliance connection.



### Related Links

* [Set-HPOVSMTPConfig](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSMTPConfig)
* [Test-HPOVEmailAlert](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Test-HPOVEmailAlert)
* [Add-HPOVSmtpAlertEmailFilter](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSmtpAlertEmailFilter)
* [Get-HPOVSmtpAlertEmailFilter](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSmtpAlertEmailFilter)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## Get-HPOVSMTPConfig
<p>
Configure appliance SMTP Reporting settings.

### SYNTAX
<p>
<pre><code>Get-HPOVSMTPConfig[ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This cmdlet will retrieve the SMTP settings for the appliance.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None. You cannot pipe objects to this cmdlet.**_

 


### Return Values

_**System.Management.Automation.PSCustomObject**_

 

Returns SMTP Email Configurtion object from the specified appliance(s).



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVSMTPConfig
</pre>
Get SMTP Email Alert configuration from the default appliance connection.



### Related Links

* [Set-HPOVSMTPConfig](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSMTPConfig)
* [Test-HPOVEmailAlert](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Test-HPOVEmailAlert)
* [Add-HPOVSmtpAlertEmailFilter](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSmtpAlertEmailFilter)
* [Get-HPOVSmtpAlertEmailFilter](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSmtpAlertEmailFilter)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## Get-HPOVSMTPConfig
<p>
Configure appliance SMTP Reporting settings.

### SYNTAX
<p>
<pre><code>Get-HPOVSMTPConfig [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This Cmdlet configures the SMTP settings for the appliance.  SMTP settings include deining the Sender EMAIL Address, SMTP relay server address, SMTP relay server TCP port, optional password, and if SMTP alerting is enabled or disabled.

Currently, HPE OneView does not support Secure SMTP, even though the TCP Port can be modified.  Using the SmtpPort parameter is to specify an alternate TCP Port than the default TCP/25.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None. You cannot pipe objects to this Cmdlet.**_

 


### Return Values

_**HPOneView.Appliance.SmtpConfiguration**_

 

Returns SMTP Configuration object.


 _**System.Collections.ArrayList &lt;HPOneView.Appliance.SmtpConfiguration&gt;**_

 

Multiple SMTP Configuration objects, one per appliance connection.




### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVSMTPConfig
</pre>
Get current SMPT configuration of the connected appliance(s).


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVSMTPConfig
</pre>
Get current SMPT configuration from the MyAppliance.domain.com connected appliance.



### Related Links

* [Set-HPOVSMTPConfig](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSMTPConfig)
* [Add-HPOVSmtpAlertEmailFilter](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSmtpAlertEmailFilter)


***
<div align=right><a href="#Top">Top</a></div>

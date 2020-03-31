:information_source: <strong>Note:</strong> This Wiki is no longer the source for HPE OneView PowerShell Library documentation.  The new location is <a href="https://hpe-docs.gitbook.io/posh-hponeview/">here</a>.

Please update your local offline help system using `Get-Help <ModuleName>` to dwonload the latest offline help contents.
 <h4><a href="#5.00">Library Version 5.00</a></h4>
 <h4><a href="#4.20">Library Version 4.20</a></h4>
 <a name="
"></a>

### <u>HPE OneView 
 Library</u>

## 5.00
<p>
Test-HPOVApplianceAuditLogForwarding

### Syntax
<p>
<pre><code>Test-HPOVApplianceAuditLogForwarding [[-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Description
<p>
This Cmdlet will generate a syslog message to test connectivity to the appliance configured remote Syslog server.

Minimum required privileges: Infrastructure administrator

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Specify one or more [HPOneView.Appliance.Connection] object(s) or Name property value(s).

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None. You cannot pipe objects to this Cmdlet.**_

 


### Return Values



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Test-HPOVApplianceAuditLogForwarding</pre>
Generate audit log test message.



### Related Links

* [Get-HPOVApplianceAuditLogForwarding](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceAuditLogForwarding)
* [Set-HPOVApplianceAuditLogForwarding](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVApplianceAuditLogForwarding)
* [Online: ](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Online: )


***
<div align=right><a href="#Top">Top</a></div>
 <a name="
"></a>

### <u>HPE OneView 
 Library</u>

## 4.20
<p>
Test-HPOVApplianceAuditLogForwarding

### Syntax
<p>
<pre><code>Test-HPOVApplianceAuditLogForwarding [[-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Description
<p>
This Cmdlet will generate a syslog message to test connectivity to the appliance configured remote Syslog server.

Required permissions: Infrastructure administrator

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None. You cannot pipe objects to this cmdlet.**_

 


### Return Values



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Test-HPOVApplianceAuditLogForwarding
</pre>
Generate audit log test message.



### Related Links

* [Get-HPOVApplianceAuditLogForwarding](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceAuditLogForwarding)
* [Set-HPOVApplianceAuditLogForwarding](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVApplianceAuditLogForwarding)


***
<div align=right><a href="#Top">Top</a></div>

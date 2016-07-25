<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
<a name="2.00"></a>
### <u>HPE OneView 2.00 Library</u>
<p>
## Disable-HPOVRemoteSyslog
<p>
Disable remote syslog.
### SYNTAX
<p>
<pre><code>Disable-HPOVRemoteSyslog [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
The remoteSyslog API provides the ability to configure remote logging on devices managed by OneView.  This Cmdlet handles disabling the remote syslog configuration.  Only a single destination can be set.  When configured, the HPE OneView appliance will deploy the SysLog settings to managed resources automatically.

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**None. You cannot pipe objects to this Cmdlet.**_
<p> <p>### Return Values

_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
<p> 
 If successful, returns Appliance Async Task object to monitor.
<p> _**System.Collections.ArrayList &lt;HPOneView.Appliance.TaskResource&gt;**_
<p> 
 Collection of Appliance Async Task objects to monitor.
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Disable-HPOVRemoteSyslog | Wait-HPOVTaskComplete
</pre><p>
Disable remote syslog configuration on all connected appliances.

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Disable-HPOVRemoteSyslog -ApplianceConnection appliance1.domain.com | Wait-HPOVTaskComplete
</pre><p>
Disable remote syslog configuration on the specific connected appliance.

### Related Links

* [Get-HPOVRemoteSyslog] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVRemoteSyslog)
* [Set-HPOVRemoteSyslog] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVRemoteSyslog)
* [Enable-HPOVRemoteSyslog] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Enable-HPOVRemoteSyslog)
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)

<div align=right><a href="#Top">Top</a></div>


<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
<a name="2.00"></a>
### <u>HPE OneView 2.00 Library</u>
<p>
## Update-HPOVSanManager
<p>
Refresh SAN Manager and it's configuration.
### SYNTAX
<p>
<pre><code>Update-HPOVSanManager [-SANManager] &lt;Object&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
This Cmdlet is used to refresh a SAN Managers configuration.  You can provide the Name or Object of a single or multiple SAN Managers.

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -SANManager &lt;Object&gt;<p>
Aliases [-Name]
Managed SAN Name or Object to update.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**HPOneView.Storage.SanManager [System.Management.Automation.PSCustomObject]**_
<p> SAN Manager resource object from Get-HPOVSanManager.
<p> _**System.Array**_
<p> Multiple SAN Manager resource objects from Get-HPOVSanManager.
<p>### Return Values

_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
<p> Async Task to update SAN Manager
<p> _**System.Array**_
<p> Single or Multiple Resources
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Update-HPOVSanManager -name bna.contoso.com | Wait-HPOVTaskComplete
</pre><p>
Refreshes the SAN Manager

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVSanManager | Update-HPOVSanManager | Wait-HPOVTaskComplete
</pre><p>
Refreshes all SAN Managers on the appliance.

### Related Links

* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSanManager)
* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager)
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager)
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager)

<div align=right><a href="#Top">Top</a></div>

<a name="1.20"></a>
### <u>HPE OneView 1.20 Library</u>
<p>
## Update-HPOVSanManager
<p>
Refresh SAN Manager and it's configuration.
### SYNTAX
<p>
<pre><code>Update-HPOVSanManager [-SANManager] &lt;SANManager&gt; [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
This cmdlet is used to refresh a SAN Managers configuration.  You can provide the Name, URI or Object of a single or multiple SAN Managers.

### Parameters

-SANManager &lt;SANManager&gt;<p>
Aliases [-Name]
Managed SAN Name, URI or Object to update.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**System.Array**_
<p> Multiple Async Tasks to update SAN Managers<p> _**&gt;HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
<p> Async Task to update SAN Manager<p>### Return Values

_**System.Array**_
<p> Single or Multiple Resources
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Update-HPOVSanManager -name bna.contoso.com
</pre><p>
Refreshes the SAN Manager

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVSanManager | Update-HPOVSanManager
</pre><p>
Refreshes all SAN Managers on the appliance.

### Related Links

* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSanManager)
* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager)
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager)
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager)

<div align=right><a href="#Top">Top</a></div>


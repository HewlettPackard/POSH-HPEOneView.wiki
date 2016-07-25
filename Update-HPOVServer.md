<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
<a name="2.00"></a>
### <u>HPE OneView 2.00 Library</u>
<p>
## Update-HPOVServer
<p>
Refresh the state of a server resource.
### SYNTAX
<p>
<pre><code>Update-HPOVServer [-Server] &lt;Object&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
By using this Cmdlet, you can manually refresh the connection between the appliance and server hardware by using the Refresh option on the Actions menu. You must refresh server hardware if it has lost connectivity or if it is not synchronized with the appliance. Connectivity loss can occur during normal appliance operation. A device can become unsynchronized if you make changes to it outside of the appliance

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Server &lt;Object&gt;<p>
Aliases [-name]
The Server object or Name, or can be a Server Profile object.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**System.String**_
<p> Server Hardware Name
<p> _**HPOneview.ServerHardware {System.Management.Automation.PSCustomObject}**_
<p> Server Hardware Resource
<p> _**HPOneview.ServerProfile {System.Management.Automation.PSCustomObject}**_
<p> Server Profile Resource
<p>### Return Values

_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
<p> Async task that tracks the server refresh request.
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVServer "Encl1, Bay 1" | Update-HPOVServer | Wait-HPOVTaskComplete
</pre><p>
Refresh the state of the provided server hardware device.

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> $task = Get-HPOVServerProfile "Profile1" -ApplianceConnection "MyAppliance.domain.com" | Update-HPOVServer
</pre><p>
Refresh the state of the server hardware device assigned to the Server Profile object.

### Related Links

* [Get-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServer)
* [Add-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVServer)
* [Get-HPOVIloSso] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVIloSso)
* [Start-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Start-HPOVServer)
* [Stop-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Stop-HPOVServer)
* [Restart-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Restart-HPOVServer)
* [Get-HPOVServerProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServerProfile)

<div align=right><a href="#Top">Top</a></div>

<a name="1.20"></a>
### <u>HPE OneView 1.20 Library</u>
<p>
## Update-HPOVServer
<p>
Refresh the state of a server resource.
### SYNTAX
<p>
<pre><code>Update-HPOVServer [-Server] &lt;Server&gt; [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
By using this Cmdlet, you can manually refresh the connection between the appliance and server hardware by using the Refresh option on the Actions menu. You must refresh server hardware if it has lost connectivity or if it is not synchronized with the appliance. Connectivity loss can occur during normal appliance operation. A device can become unsynchronized if you make changes to it outside of the appliance

### Parameters

-Server &lt;Server&gt;<p>
Aliases [-name]
The Server object or Name, or can be a Server Profile object.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**System.String**_
<p> Server Hardware Name<p> _**System.Management.Automation.PSCustomObject**_
<p> Server Hardware Resource<p> _**System.Management.Automation.PSCustomObject**_
<p> Server Profile Resource<p>### Return Values

_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
<p> Async task that tracks the server refresh request.
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVServer "Encl1, Bay 1" | Update-HPOVServer | Wait-HPOVTaskComplete
</pre><p>
Refresh the state of the provided server hardware device.

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> $task = Get-HPOVServerProfile "Profile1" | Update-HPOVServer
</pre><p>
Refresh the state of the server hardware device assigned to the Server Profile object.

### Related Links

* [Get-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServer)
* [Add-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVServer)
* [Get-HPOVIloSso] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVIloSso)
* [Set-HPOVServerPower] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVServerPower)
* [Get-HPOVServerProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServerProfile)

<div align=right><a href="#Top">Top</a></div>


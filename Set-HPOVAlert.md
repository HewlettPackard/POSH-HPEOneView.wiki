<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
<a name="2.00"></a>
### <u>HPE OneView 2.00 Library</u>
<p>
## Set-HPOVAlert
<p>
Change status of an alert.
### SYNTAX
<p>
<pre><code>Set-HPOVAlert [-Alert] &lt;Object&gt; [-AssignToUser] &lt;String&gt; [-Notes] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Set-HPOVAlert [-Alert] &lt;Object&gt;[ [-Active] &lt;SwitchParameter&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Set-HPOVAlert [-Alert] &lt;Object&gt;[ [-Cleared] &lt;SwitchParameter&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
Alerts can be in one of two administratively controlled states: Active or Cleared.  This Cmdlet allows the administrator to change the status of an alert to either Active or Cleared.

In order for an Administrator to change the status of an Alert, the Administrator must be assigned to the respective resource role (Network, Server, Storage, or Infrastructure.)

### Parameters

-Active &lt;SwitchParameter&gt;<p>
Change the alert to 'Active' status.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Alert &lt;Object&gt;<p>
The alert to be cleared.  Can be URI or resource object.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -AssignToUser &lt;String&gt;<p>
The users name in String value to assign the alert to.  The user name does not require, nor is mapped to, a local user account.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Cleared &lt;SwitchParameter&gt;<p>
Change the alert to 'Cleared' status.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Notes &lt;String&gt;<p>
Notes of the action for the alert.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**System.String**_
<p> Alert Name or URI.
<p> _**System.Management.Automation.PSCustomObject**_
<p> Alert resource object (i.e. Get-HPOVAlert).
<p>### Return Values

_**HPOneView.Alert [System.Management.Automation.PSCustomObject]**_
<p> The updated alert.
<p> _**System.Collections.ArrayLIst &lt;HPOneView.Alert&gt;**_
<p> Multiple updated alert resources.
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVAlert -AlertState Active | Set-HPOVAlert -Cleared
</pre><p>
Get all alerts in an 'Active' state, and set their state to 'Cleared'.

### Related Links

* [Get-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAlert)
* [Set-HPOVAlertAssignToUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVAlertAssignToUser)

<div align=right><a href="#Top">Top</a></div>

<a name="1.20"></a>
### <u>HPE OneView 1.20 Library</u>
<p>
## Set-HPOVAlert
<p>
Change status of an alert.
### SYNTAX
<p>
<pre><code>Set-HPOVAlert [-alert] &lt;alert&gt;[ [-notes] &lt;notes&gt;][ [-cleared] &lt;cleared&gt;] [-active] &lt;active&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Set-HPOVAlert [-alert] &lt;alert&gt;[ [-notes] &lt;notes&gt;] [-cleared] &lt;cleared&gt;[ [-active] &lt;active&gt;] [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
Alerts can be in one of two administratively controlled states: Active or Cleared.  This CMDLET allows the administrator to change the status of an alert to either Active or Cleared.

In order for an Administrator to change the status of an Alert, the Administrator must be assigned to the respective resource role (Network, Server, Storage, or Infrastructure.)

### Parameters

-alert &lt;alert&gt;<p>
The alert to be cleared.  Can be URI or resource object.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -notes &lt;notes&gt;<p>
Notes of the action for the alert.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -cleared &lt;cleared&gt;<p>
Change the alert to 'Cleared' status.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -active &lt;active&gt;<p>
Change the alert to 'Active' status.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**System.String**_
<p> Alert Name or URI.<p> _**System.Management.Automation.PSCustomObject**_
<p> Alert resource object (i.e. Get-HPOVAlert).<p>### Return Values

_**HPOneView.Alert [System.Management.Automation.PSCustomObject]**_
<p> The updated alert.
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Clear-HPOVAlert /rest/alerts/11 -cleared
</pre><p>
Clears the alert.

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVAlert
</pre><p>


### Related Links

* [Get-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAlert)
* [Set-HPOVAlertAssignToUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVAlertAssignToUser)

<div align=right><a href="#Top">Top</a></div>


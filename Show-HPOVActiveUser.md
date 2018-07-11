<a name="top"></a>
 <h4><a href="#4.10">Library Version 4.10</a></h4>
 <h4><a href="#4.00">Library Version 4.00</a></h4>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <a name="4.10"></a>

### <u>HPE OneView 4.10 Library</u>

## Show-HPOVActiveUser
<p>
Get all logged in users to the appliance.

### SYNTAX
<p>
<pre><code>Show-HPOVActiveUser[ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Get all logged in users to the connected appliance(s).  The Cmdlet will generate what user accounts, which authentication provider, client host address and login time are established to the appliance.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_

 



### Return Values

_**HPOneView.Appliance.ActiveUserSession**_

 

The currently logged in user account object.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Show-HPOVActiveUser
</pre>
Show logged in user accounts.




### Related Links

* [Connect-HPOVMgmt](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)
* [Disconnect-HPOVMgmt](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Disconnect-HPOVMgmt)
* [New-HPOVResource](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVResource)
* [Remove-HPOVResource](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVResource)
* [Send-HPOVRequest](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Send-HPOVRequest)
* [Set-HPOVApplianceDefaultConnection](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVApplianceDefaultConnection)
* [Set-HPOVEulaStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVEulaStatus)
* [Set-HPOVInitialPassword](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVInitialPassword)
* [Set-HPOVResource](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVResource)
* [Get-HPOVCommandTrace](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVCommandTrace)
* [Wait-HPOVApplianceStart](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVApplianceStart)
* [Wait-HPOVTaskComplete](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)
* [Wait-HPOVTaskStart](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskStart)
* [Invoke-HPOVWebBrowser](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Invoke-HPOVWebBrowser)
* [Pop-HPOVAppliancePermission](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Pop-HPOVAppliancePermission)
* [Push-HPOVAppliancePermission](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Push-HPOVAppliancePermission)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="4.00"></a>

### <u>HPE OneView 4.00 Library</u>

## Show-HPOVActiveUser
<p>
Get HPE Synergy Image Streamer deployment plan parameters.

### SYNTAX
<p>
<pre><code>Show-HPOVActiveUser[ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
HPE Synergy Image Streamer allows administrators to rapidly provision stateless operating systems along with bare metal provisioning.  An OS Deployment Plan dicates the characteristics of the OS, including vendor, version, boot disk size, and OS personalization parameters.  This Cmdlet will return OS Deployment Plan available and editable parameters.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**HPOneView.Appliance.OSDeploymentPlan [System.Management.Automation.PSCustomObject]**_

 The OS Deployment Plan from Get-HPOVOSDeploymentPlan.



### Return Values

_**HPOneView.ServerProfile.OSDeployment.OSDeploymentParameter**_

 

The object containined the Name of the parameter, and its default Value.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Get-HPOVOSDeploymentPlan -Name 'RHEL 7.2 OS' -ErrorAction Stop | Get-HPOVOSDeploymentPlanAttribute</pre>
Return OS Deployment Plan parameters from the 'RHEL 7.2 OS' deployment plan.



### Related Links

* [Get-HPOVOSDeploymentPlan](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVOSDeploymentPlan)
* [New-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfile)
* [Get-HPOVOSDeploymentServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVOSDeploymentServer)
* [Get-HPOVOSDeploymentServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVOSDeploymentServer)
* [New-HPOVOSDeploymentServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVOSDeploymentServer)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Show-HPOVActiveUser
<p>
Get HPE Synergy Image Streamer deployment plan parameters.

### SYNTAX
<p>
<pre><code>Show-HPOVActiveUser[ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
HPE Synergy Image Streamer allows administrators to rapidly provision stateless operating systems along with bare metal provisioning.  An OS Deployment Plan dicates the characteristics of the OS, including vendor, version, boot disk size, and OS personalization parameters.  This Cmdlet will return OS Deployment Plan available and editable parameters.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**HPOneView.Appliance.OSDeploymentPlan [System.Management.Automation.PSCustomObject]**_

 The OS Deployment Plan from Get-HPOVOSDeploymentPlan.



### Return Values

_**HPOneView.ServerProfile.OSDeployment.OSDeploymentParameter**_

 

The object containined the Name of the parameter, and its default Value.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Get-HPOVOSDeploymentPlan -Name 'RHEL 7.2 OS' -ErrorAction Stop | Get-HPOVOSDeploymentPlanAttribute</pre>
Return OS Deployment Plan parameters from the 'RHEL 7.2 OS' deployment plan.



### Related Links

* [Get-HPOVOSDeploymentPlan](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVOSDeploymentPlan)
* [New-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfile)
* [Get-HPOVOSDeploymentServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVOSDeploymentServer)
* [Get-HPOVOSDeploymentServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVOSDeploymentServer)
* [New-HPOVOSDeploymentServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVOSDeploymentServer)


***
<div align=right><a href="#Top">Top</a></div>

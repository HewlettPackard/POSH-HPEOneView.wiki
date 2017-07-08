<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Get-HPOVEulaStatus
<p>
Retrieve EULA status.

### SYNTAX
<p>
<pre><code>Get-HPOVEulaStatus [-Appliance] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Determine if the EULA for the specified appliance needs to be accepted.  This is typically called during First Time Setup of the appliance.

This Cmdlet supports an unauthenticated request.  If attempting to get the EULA status of an appliance not yet configured, provide the IP Address or FQDN of the appliance.  A temporary ApplianceConnection will be created then removed in the ${Global:ConnectedSessions} tracker.


### Parameters

-Appliance &lt;Object&gt;<p>
The FQDN, IP Address or HPOneView.Appliance.Connection of an HPE OneView appliance must be provided.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**HPOneView.Appliance.EulaStatus**_
 
Object that returns the Appliance Name and if the EULA has been accepted with a boolean 'Accepted' property.


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVEulaStatus -Appliance myappliance.domain.com

Appliance              Accepted
---------              --------
myappliance.domain.com    False</pre>
Get the EULA status from myappliance.domain.com


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> $Connection = Connect-HPOVMgmt -Appliance myappliance.domain.com -Username Administrator -Password MyPassw0rd
PS C:\> Get-HPOVEulaStatus -Appliance $Connection

Appliance              Accepted
---------              --------
myappliance.domain.com    False</pre>
COnnecto to an appliance, then get the EULA status from myappliance.domain.com



### Related Links

* [Set-HPOVEulaStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVEulaStatus)
* [Connect-HPOVMgmt](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## Get-HPOVEulaStatus
<p>
Retrieve EULA status.

### SYNTAX
<p>
<pre><code>Get-HPOVEulaStatus [-Appliance] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Determine if the EULA for the specified appliance needs to be accepted.  This is typically called during First Time Setup of the appliance.

This Cmdlet supports an unauthenticated request.  If attempting to get the EULA status of an appliance not yet configured, provide the IP Address or FQDN of the appliance.  A temporary ApplianceConnection will be created then removed in the ${Global:ConnectedSessions} tracker.


### Parameters

-Appliance &lt;Object&gt;<p>
The FQDN, IP Address or HPOneView.Appliance.Connection of an HPE OneView appliance must be provided.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**HPOneView.Appliance.EulaStatus**_
 
Object that returns the Appliance Name and if the EULA has been accepted with a boolean 'Accepted' property.


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVEulaStatus -Appliance myappliance.domain.com

Appliance              Accepted
---------              --------
myappliance.domain.com    False</pre>
Get the EULA status from myappliance.domain.com


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> $Connection = Connect-HPOVMgmt -Appliance myappliance.domain.com -Username Administrator -Password MyPassw0rd
PS C:\> Get-HPOVEulaStatus -Appliance $Connection

Appliance              Accepted
---------              --------
myappliance.domain.com    False</pre>
COnnecto to an appliance, then get the EULA status from myappliance.domain.com



### Related Links

* [Set-HPOVEulaStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVEulaStatus)
* [Connect-HPOVMgmt](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## Get-HPOVEulaStatus
<p>
Retrieve EULA status.

### SYNTAX
<p>
<pre><code>Get-HPOVEulaStatus [-Appliance] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Determine if the EULA for the specified appliance needs to be accepted.  This is typically called during First Time Setup of the appliance.


### Parameters

-Appliance &lt;Object&gt;<p>
The FQDN or IP Address of an HPE OneView appliance must be provided.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_
 


### Return Values

_**System.Boolean**_
 
True if the appliance requires the EULA to be accepted, otherwise False.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVEulaStatus -appliance myappliance.acme.com
</pre>
Get the EULA status from myappliance.acme.com



### Related Links

* [Set-HPOVEulaStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVEulaStatus)
* [Connect-HPOVMgmt](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

## Get-HPOVEulaStatus
<p>
Retrieve EULA status.

### SYNTAX
<p>
<pre><code>Get-HPOVEulaStatus[ [-appliance] &lt;appliance&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Determine if the EULA for the specified appliance needs to be accepted.  This is typically called during First Time Setup of the appliance.


### Parameters

-appliance &lt;appliance&gt;<p>
The hostname or IP address of the HP OneView appliance. If not specified, a connection must already be established with Connect-HPOVMgmt.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**System.Boolean**_
 
True if the appliance requires the EULA to be accepted, otherwise False.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVEulaStatus -appliance "myappliance.acme.com"
</pre>
Get the EULA status from myappliance.acme.com



### Related Links

* [Set-HPOVEulaStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVEulaStatus)
* [Connect-HPOVMgmt](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


***
<div align=right><a href="#Top">Top</a></div>

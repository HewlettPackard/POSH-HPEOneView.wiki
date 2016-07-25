<a name="top"></a>
#### <a href="#2.00">Library Version 2.00</a>
#### <a href="#1.20">Library Version 1.20</a>
<a name="2.00"></a>
### <u>HPE OneView 2.00 Library</u>

## Get-HPOVEulaStatus
<p>
Retrieve EULA status.

### SYNTAX
<p>
<pre><code>Get-HPOVEulaStatus [-Appliance] &lt;String&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Determine if the EULA for the specified appliance needs to be accepted.  This is typically called during First Time Setup of the appliance.


### Parameters

-Appliance &lt;String&gt;<p>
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

* [Set-HPOVEulaStatus] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVEulaStatus)
* [Connect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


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

* [Set-HPOVEulaStatus] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVEulaStatus)
* [Connect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


***
<div align=right><a href="#Top">Top</a></div>


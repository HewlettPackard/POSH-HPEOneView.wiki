<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
<a name="2.00"></a>
### <u>HPE OneView 2.00 Library</u>
<p>
## Get-HPOVManagedSan
<p>
Retrieve Managed SAN resource(s).
### SYNTAX
<p>
<pre><code>Get-HPOVManagedSan [-Name] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
This Cmdlet is used to display or list the available Managed SAN resources in the appliance.

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
Managed SAN Name to retrieve.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_
<p> <p>### Return Values

_**HPOneView.Storage.ManagedSan [System.Management.Automation.PSCustomObject]**_
<p> Single Resource
<p> _**System.Collections.ArrayList &lt;HPOneView.Storage.ManagedSan&gt;**_
<p> Multiple Resources
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVManagedSan
Name     State Status Network              Zoned Automated Zoning
----     ----- ------ -------              ----- ----------------
Fabric A Ready OK     BNA Managed Fabric A Zoned             True
</pre><p>
Fabric B Ready OK     BNA Managed Fabric B Zoned             True

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVManagedSan "Fabric A"
Name     State Status Network              Zoned Automated Zoning
----     ----- ------ -------              ----- ----------------
Fabric A Ready OK     BNA Managed Fabric A Zoned             True

</pre><p>
Show the 'Fabric A' Managed SAN resource object.

### Related Links

* [Set-HPOVManagedSan] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVManagedSan)
* [Show-HPOVSanEndpoint] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVSanEndpoint)
* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager)
* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSanManager)
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager)
* [Update-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVSanManager)
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager)

<div align=right><a href="#Top">Top</a></div>

<a name="1.20"></a>
### <u>HPE OneView 1.20 Library</u>
<p>
## Get-HPOVManagedSan
<p>
Retrieve Managed SAN resource(s).
### SYNTAX
<p>
<pre><code>Get-HPOVManagedSan[ [-Name] &lt;Name&gt;][ [-List] &lt;List&gt;] [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
This cmdlet is used to display or list the available Managed SAN resources in the appliance.

### Parameters

-Name &lt;Name&gt;<p>
OPTIONAL. Managed SAN Name to retrieve.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -List &lt;List&gt;<p>
Display the Managed SAN resources in list format for easier reading. Default will be resource object.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
<p> <p>### Return Values

_**HPOneView.Storage.ManagedSan [System.Management.Automation.PSCustomObject]**_
<p> Single Resource
<p> _**System.Array**_
<p> Multiple Resources
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVManagedSan -list
Name     State Status Network              Zoned Automated Zoning
----     ----- ------ -------              ----- ----------------
Fabric A Ready OK     BNA Managed Fabric A Zoned             True
</pre><p>
Fabric B Ready OK     BNA Managed Fabric B Zoned             True

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVManagedSan "Fabric A"
</pre><p>
Show the 'Fabric A' Managed SAN resource object.

### Related Links

* [Set-HPOVManagedSan] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVManagedSan)
* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager)
* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSanManager)
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager)
* [Update-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVSanManager)
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager)

<div align=right><a href="#Top">Top</a></div>


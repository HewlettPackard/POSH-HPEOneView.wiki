<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Get-HPOVManagedSan
<p>
Retrieve Managed SAN resource(s).

### SYNTAX
<p>
<pre><code>Get-HPOVManagedSan [-Name] &lt;String&gt;[ [-Label] &lt;String&gt;] [-ApplianceConnection] &lt;Array&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This cmdlet is used to display or list the available Managed SAN resources in the appliance.


### Parameters

-ApplianceConnection &lt;Array&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Label &lt;String&gt;<p>
Specify the label associated with resources.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
Aliases [-Fabric]
Managed SAN Name to retrieve.

<table><tbody><tr><td>Aliases</td><td>Fabric</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_

 



### Return Values

_**HPOneView.Storage.ManagedSan [System.Management.Automation.PSCustomObject]**_

 

Single Resource


 _**System.Collections.ArrayList **_

 

Multiple Resources




### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Get-HPOVManagedSan
Name     State Status Network              Zoned Automated Zoning
----     ----- ------ -------              ----- ----------------
Fabric A Ready OK     BNA Managed Fabric A Zoned             True
</pre>
Return all managed SAN resources.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
Get-HPOVManagedSan "Fabric A"
</pre>
Show the 'Fabric A' Managed SAN resource object.



### Related Links

* [Set-HPOVManagedSan](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVManagedSan)
* [Get-HPOVSanManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager)
* [Add-HPOVSanManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSanManager)
* [Set-HPOVSanManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager)
* [Update-HPOVSanManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVSanManager)
* [Remove-HPOVSanManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager)
* [Get-HPOVSanZone](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanZone)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## Get-HPOVManagedSan
<p>
Retrieve Managed SAN resource(s).

### SYNTAX
<p>
<pre><code>Get-HPOVManagedSan [-Name] &lt;String&gt;[ [-Label] &lt;String&gt;] [-ApplianceConnection] &lt;Array&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This cmdlet is used to display or list the available Managed SAN resources in the appliance.


### Parameters

-ApplianceConnection &lt;Array&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Label &lt;String&gt;<p>
Specify the label associated with resources.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
Aliases [-Fabric]
Managed SAN Name to retrieve.

<table><tbody><tr><td>Aliases</td><td>Fabric</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_

 



### Return Values

_**HPOneView.Storage.ManagedSan [System.Management.Automation.PSCustomObject]**_

 

Single Resource


 _**System.Collections.ArrayList **_

 

Multiple Resources




### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVManagedSan
Name     State Status Network              Zoned Automated Zoning
----     ----- ------ -------              ----- ----------------
Fabric A Ready OK     BNA Managed Fabric A Zoned             True
</pre>
Return all managed SAN resources.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVManagedSan "Fabric A"
</pre>
Show the 'Fabric A' Managed SAN resource object.



### Related Links

* [Set-HPOVManagedSan](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVManagedSan)
* [Get-HPOVSanManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager)
* [Add-HPOVSanManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSanManager)
* [Set-HPOVSanManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager)
* [Update-HPOVSanManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVSanManager)
* [Remove-HPOVSanManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager)
* [Get-HPOVSanZone](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanZone)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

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

<table><tbody><tr><td>Aliases</td><td>Fabric</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_

 


### Return Values

_**HPOneView.Storage.ManagedSan [System.Management.Automation.PSCustomObject]**_

 

Single Resource


 _**System.Collections.ArrayList &lt;HPOneView.Storage.ManagedSan&gt;**_

 

Multiple Resources




### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVManagedSan
Name     State Status Network              Zoned Automated Zoning
----     ----- ------ -------              ----- ----------------
Fabric A Ready OK     BNA Managed Fabric A Zoned             True
</pre>
Fabric B Ready OK     BNA Managed Fabric B Zoned             True


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVManagedSan "Fabric A"
Name     State Status Network              Zoned Automated Zoning
----     ----- ------ -------              ----- ----------------
Fabric A Ready OK     BNA Managed Fabric A Zoned             True

</pre>
Show the 'Fabric A' Managed SAN resource object.



### Related Links

* [Set-HPOVManagedSan](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVManagedSan)
* [Show-HPOVSanEndpoint](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVSanEndpoint)
* [Get-HPOVSanManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager)
* [Add-HPOVSanManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSanManager)
* [Set-HPOVSanManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager)
* [Update-HPOVSanManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVSanManager)
* [Remove-HPOVSanManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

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

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -List &lt;List&gt;<p>
Display the Managed SAN resources in list format for easier reading. Default will be resource object.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**HPOneView.Storage.ManagedSan [System.Management.Automation.PSCustomObject]**_
 
Single Resource

 _**System.Array**_
 
Multiple Resources



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVManagedSan -list
Name     State Status Network              Zoned Automated Zoning
----     ----- ------ -------              ----- ----------------
Fabric A Ready OK     BNA Managed Fabric A Zoned             True
</pre>
Fabric B Ready OK     BNA Managed Fabric B Zoned             True


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVManagedSan "Fabric A"
</pre>
Show the 'Fabric A' Managed SAN resource object.



### Related Links

* [Set-HPOVManagedSan](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVManagedSan)
* [Get-HPOVSanManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager)
* [Add-HPOVSanManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSanManager)
* [Set-HPOVSanManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager)
* [Update-HPOVSanManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVSanManager)
* [Remove-HPOVSanManager](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager)


***
<div align=right><a href="#Top">Top</a></div>

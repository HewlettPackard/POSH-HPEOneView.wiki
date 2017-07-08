<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Remove-HPOVResource
<p>
Remove existing resource(s).

### SYNTAX
<p>
<pre><code>Remove-HPOVResource [-InputObject] &lt;Object&gt; [-ApplianceConnection] &lt;Object&gt;[ [-force] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Removes a resource identified by either the resource uri or a resource object.  Remove-HPOVResource can be called with either -nameOrUri or -resource.  

	*** This cmdlet will not prompt for delete confirmation. Please use with caution. ***


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -InputObject &lt;Object&gt;<p>
Aliases [-ro, -name, -uri, -nameOruri]
A resource to be deleted. Value can be either resource object, Name or URI.

<table><tbody><tr><td>Aliases</td><td>ro, nameOruri, uri, name, Resource</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -force &lt;SwitchParameter&gt;<p>
Invoke switch force-delete the resource when OneView can no longer communicate with the resource and removal is needed.  -Force is not a PowerShell option, rather an HPE OneView API feature.  This does not override the -Confirm PowerShell option. Not all resources support force-delete.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Management.Automation.PSCustomObject**_
 A valid resource object first retrieved by a call to a Get-HPOV*** cmdlet



### Return Values

_**System.Management.Automation.PSCustomObject**_
 
Removal async task


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Remove-HPOVResource -Resource "/rest/resource/1234-5678-9123"
</pre>
Removes the resource specified by the URI.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Remove-HPOVResource -nameOrUri "ServerProfile-A"
</pre>
Removes the resource named "ServerProfile-A".  If multiple resources exist with the name "ServerProfile-A", an error is returned.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> $MyResourceObject = send-hpovrequest "/rest/resource/1234-5678-9123"
PS C:\> Remove-HPOVResource -Resource $MyResourceObject

</pre>
Removes the resource $MyReSourceObject.



### Related Links

* [Send-HPOVRequest](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Send-HPOVRequest)
* [New-HPOVResource](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVResource)
* [Set-HPOVResource](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVResource)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## Remove-HPOVResource
<p>
Remove existing resource(s).

### SYNTAX
<p>
<pre><code>Remove-HPOVResource [-InputObject] &lt;Object&gt; [-ApplianceConnection] &lt;Object&gt;[ [-force] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Removes a resource identified by either the resource uri or a resource object.  Remove-HPOVResource can be called with either -nameOrUri or -resource.  
        
*** This cmdlet will not prompt for delete confirmation. Please use with caution. ***


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -InputObject &lt;Object&gt;<p>
Aliases [-ro, -name, -uri, -nameOruri]
A resource to be deleted. Value can be either resource object, Name or URI.

<table><tbody><tr><td>Aliases</td><td>ro, nameOruri, uri, name, Resource</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -force &lt;SwitchParameter&gt;<p>
Invoke switch force-delete the resource when OneView can no longer communicate with the resource and removal is needed.  -Force is not a PowerShell option, rather an HPE OneView API feature.  This does not override the -Confirm PowerShell option. Not all resources support force-delete.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Management.Automation.PSCustomObject**_
 A valid resource object first retrieved by a call to a Get-HPOV*** cmdlet



### Return Values

_**System.Management.Automation.PSCustomObject**_
 
Removal async task


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Remove-HPOVResource -Resource "/rest/resource/1234-5678-9123"
</pre>
Removes the resource specified by the URI.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Remove-HPOVResource -nameOrUri "ServerProfile-A"
</pre>
Removes the resource named "ServerProfile-A".  If multiple resources exist with the name "ServerProfile-A", an error is returned.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> $MyResourceObject = send-hpovrequest "/rest/resource/1234-5678-9123"
PS C:\> Remove-HPOVResource -Resource $MyResourceObject

</pre>
Removes the resource $MyReSourceObject.



### Related Links

* [Send-HPOVRequest](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Send-HPOVRequest)
* [New-HPOVResource](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVResource)
* [Set-HPOVResource](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVResource)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## Remove-HPOVResource
<p>
Remove existing resource(s).

### SYNTAX
<p>
<pre><code>Remove-HPOVResource [-Resource] &lt;Object&gt;[ [-force] &lt;SwitchParameter&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Removes a resource identified by either the resource uri or a resource object.  Remove-HPOVResource can be called with either -nameOrUri or -resource.  
        
*** This Cmdlet will not prompt for delete confirmation. Please use with caution. ***


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value.

Default Value: ${Global:ConnectSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Resource &lt;Object&gt;<p>
Aliases [-ro, -name, -uri, -nameOruri]
A resource to be deleted. Value can be either resource object, Name or URI.

<table><tbody><tr><td>Aliases</td><td>ro, nameOruri, uri, name</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -force &lt;SwitchParameter&gt;<p>
Invoke switch force-delete the resource when OneView can no longer communicate with the resource and removal is needed.  -Force is not a PowerShell option, rather an HPE OneView API feature.  This does not override the -Confirm PowerShell option.
Not all resources support force-delete.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Management.Automation.PSCustomObject**_
 A valid resource object first retrieved by a call to a Get-HPOV*** Cmdlet



### Return Values

_**System.Management.Automation.PSCustomObject**_
 
Removal async task.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Remove-HPOVResource -Resource "/rest/resource/1234-5678-9123"
</pre>
Removes the resource specified by the URI.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Remove-HPOVResource -nameOrUri "ServerProfile-A"
</pre>
Removes the resource named "ServerProfile-A".  If multiple resources exist with the name "ServerProfile-A", an error is returned.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> $MyResourceObject = send-hpovrequest "/rest/resource/1234-5678-9123"
PS C:\> Remove-HPOVResource -Resource $MyResourceObject

</pre>
Removes the resource $MyReSourceObject.



### Related Links

* [Send-HPOVRequest](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Send-HPOVRequest)
* [New-HPOVResource](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVResource)
* [Set-HPOVResource](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVResource)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

## Remove-HPOVResource
<p>
Remove existing resource(s).

### SYNTAX
<p>
<pre><code>Remove-HPOVResource [-nameOruri] &lt;nameOruri&gt;[ [-force] &lt;force&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Remove-HPOVResource [-resource] &lt;resource&gt;[ [-force] &lt;force&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Removes a resource identified by either the resource uri or a resource object.  Remove-HPOVResource can be called with either -nameOrUri or -resource.  

*** This cmdlet will not prompt for delete confirmation. Please use with caution. ***


### Parameters

-resource &lt;resource&gt;<p>
Aliases [-ro]
A resource object to be deleted. The resource object should first be retrieved by a call to a Get-HPOVxxx call.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -nameOruri &lt;nameOruri&gt;<p>
Aliases [-name, -uri]
The name or uri of the resource to be deleted.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -force &lt;force&gt;<p>
Optional. Invoke switch force-delete the resource when OneView can no longer communicate with the resource and removal is needed.  -Force is not a PowerShell option, rather an HP OneView API feature.  This does not override the -Confirm PowerShell option.
Not all resources support force-delete.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Management.Automation.PSCustomObject**_
 A valid resource object first retrieved by a call to a Get-HPOV*** cmdlet


### Return Values

_**System.Management.Automation.PSCustomObject**_
 
Removal async task.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Remove-HPOVResource -nameOrUri "/rest/resource/1234-5678-9123"
</pre>
Removes the resource specified by the URI.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Remove-HPOVResource -nameOrUri "ServerProfile-A"
</pre>
Removes the resource named "ServerProfile-A".  If multiple resources exist with the name "ServerProfile-A", an error is returned.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> $MyResourceObject = send-hpovrequest "/rest/resource/1234-5678-9123"
PS C:\> Remove-HPOVResource -resource $MyResourceObject

</pre>
Removes the resource $MyReSourceObject.



### Related Links

* [Send-HPOVRequest](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Send-HPOVRequest)
* [New-HPOVResource](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVResource)
* [Set-HPOVResource](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVResource)


***
<div align=right><a href="#Top">Top</a></div>

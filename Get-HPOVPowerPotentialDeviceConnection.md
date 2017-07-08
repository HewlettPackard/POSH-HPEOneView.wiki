<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Get-HPOVPowerPotentialDeviceConnection
<p>
Retrieve Power Device (mPDU/Rack PDU) Potentail Connections

### SYNTAX
<p>
<pre><code>Get-HPOVPowerPotentialDeviceConnection [-PowerDevice] &lt;Object&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Obtain a collection of potential managed and unmanaged device power connections for the provided power device resoruce.  The returned value(s) will include the potential power connections that can be manually associated when not using iPDU devices.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -PowerDevice &lt;Object&gt;<p>
Aliases [-uri, -name]
The name of the power device resource.  Can provide Name, URI or Object.

<table><tbody><tr><td>Aliases</td><td>uri, name</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Management.Automation.PSCustomObject**_
 Potential managed/unmanaged device Power Delivery Device connection object


### Return Values

_**System.Collections.ArrayList**_
 
Collection of matching potential power device connection objects


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVPowerDevice "iPDU_A" | Get-HPOVPowerPotentialDeviceConnection
</pre>
Return the potential power device connections for the "iPDU_A" power delivery device.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVPowerPotentialDeviceConnection "iPDU_A"
</pre>
Return the potential power device connections for the "iPDU_A" power delivery device.



### Related Links

* [Get-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVPowerDevice)
* [Add-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVPowerDevice)
* [Remove-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVPowerDevice)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## Get-HPOVPowerPotentialDeviceConnection
<p>
Retrieve Power Device (mPDU/Rack PDU) Potentail Connections

### SYNTAX
<p>
<pre><code>Get-HPOVPowerPotentialDeviceConnection [-PowerDevice] &lt;Object&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Obtain a collection of potential managed and unmanaged device power connections for the provided power device resoruce.  The returned value(s) will include the potential power connections that can be manually associated when not using iPDU devices.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -PowerDevice &lt;Object&gt;<p>
Aliases [-uri, -name]
The name of the power device resource.  Can provide Name, URI or Object.

<table><tbody><tr><td>Aliases</td><td>uri, name</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Management.Automation.PSCustomObject**_
 Potential managed/unmanaged device Power Delivery Device connection object


### Return Values

_**System.Collections.ArrayList**_
 
Collection of matching potential power device connection objects


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVPowerDevice "iPDU_A" | Get-HPOVPowerPotentialDeviceConnection
</pre>
Return the potential power device connections for the "iPDU_A" power delivery device.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVPowerPotentialDeviceConnection "iPDU_A"
</pre>
Return the potential power device connections for the "iPDU_A" power delivery device.



### Related Links

* [Get-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVPowerDevice)
* [Add-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVPowerDevice)
* [Remove-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVPowerDevice)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## Get-HPOVPowerPotentialDeviceConnection
<p>
Retrieve Power Device (mPDU/Rack PDU) Potentail Connections

### SYNTAX
<p>
<pre><code>Get-HPOVPowerPotentialDeviceConnection [-PowerDevice] &lt;Object&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Obtain a collection of potential managed and unmanaged device power connections for the provided power device resoruce.  The returned value(s) will include the potential power connections that can be manually associated when not using iPDU devices.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -PowerDevice &lt;Object&gt;<p>
Aliases [-uri, -name]
The name of the power device resource.  Can provide Name, URI or Object.

<table><tbody><tr><td>Aliases</td><td>uri, name</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Management.Automation.PSCustomObject**_
 Potential managed/unmanaged device Power Delivery Device connection object.



### Return Values

_**System.Collections.ArrayList**_
 
Collection of matching potential power device connection objects.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVPowerDevice "iPDU_A" | Get-HPOVPowerPotentialDeviceConnection
</pre>
Return the potential power device connections for the "iPDU_A" power delivery device.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVPowerPotentialDeviceConnection "iPDU_A"
</pre>
Return the potential power device connections for the "iPDU_A" power delivery device.



### Related Links

* [Get-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVPowerDevice)
* [Add-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVPowerDevice)
* [Remove-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVPowerDevice)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

## Get-HPOVPowerPotentialDeviceConnection
<p>
Retrieve Power Device (mPDU/Rack PDU) Potentail Connections

### SYNTAX
<p>
<pre><code>Get-HPOVPowerPotentialDeviceConnection [-powerDevice] &lt;powerDevice&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Obtain a collection of potential managed and unmanaged device power connections for the provided power device resoruce.  The returned value(s) will include the potential power connections that can be manually associated when not using iPDU devices.


### Parameters

-powerDevice &lt;powerDevice&gt;<p>
Aliases [-uri, -name]
The name of the power device resource.  Can provide Name, URI or Object.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Management.Automation.PSCustomObject**_
 Potential managed/unmanaged device Power Delivery Device connection object.


### Return Values

_**System.Array**_
 
Collection of matching potential power device connection objects.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> $powerDevices = Get-HPOVPowerDevice
</pre>
Return all the power devices managed by this appliance.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVPowerDevice "mPDU_A" | Get-HPOVPowerPotentialDeviceConnection
</pre>
Return the potential power device connections for the "mPDU_A" power delivery device.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> Get-HPOVPowerPotentialDeviceConnection "mPDU_A"
</pre>
Return the potential power device connections for the "mPDU_A" power delivery device.



### Related Links

* [Get-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVPowerDevice)
* [Add-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVPowerDevice)
* [Remove-HPOVPowerDevice](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVPowerDevice)


***
<div align=right><a href="#Top">Top</a></div>

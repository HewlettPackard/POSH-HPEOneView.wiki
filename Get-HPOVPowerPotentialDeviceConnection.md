<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVPowerPotentialDeviceConnection

#### SYNOPSIS

Retrieve Power Device (mPDU/Rack PDU) Potentail Connections

#### SYNTAX

<pre><code> Get-HPOVPowerPotentialDeviceConnection [-PowerDevice] &lt;Object&gt; [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain a collection of potential managed and unmanaged device power connections for the provided power device resoruce.  The returned value(s) will include the potential power connections that can be manually associated when not using iPDU devices.

#### PARAMETERS


`-PowerDevice <Object>`

	Aliases [-uri, -name] 

 The name of the power device resource.  Can provide Name, URI or Object. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>1</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ApplianceConnection [<Object>]`

	Aliases [-Appliance] 

  
 Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used. 
  
 Default Value: ${Global:ConnectedSessions} | ? Default 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>(${Global:ConnectedSessions} | ? Default) </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByPropertyName)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Potential managed/unmanaged device Power Delivery Device connection object.
 <p>

#### OUTPUTS
_**System.Collections.ArrayList**_
 <p> Collection of matching potential power device connection objects.
 <p>
#### RELATED LINKS

* [Get-HPOVPowerDevice] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVPowerDevice) 
* [Add-HPOVPowerDevice] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVPowerDevice) 
* [Remove-HPOVPowerDevice] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVPowerDevice)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVPowerDevice "iPDU_A" | Get-HPOVPowerPotentialDeviceConnection

</pre>
Return the potential power device connections for the "iPDU_A" power delivery device.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVPowerPotentialDeviceConnection "iPDU_A"

</pre>
Return the potential power device connections for the "iPDU_A" power delivery device.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVPowerPotentialDeviceConnection

#### SYNOPSIS

Retrieve Power Device (mPDU/Rack PDU) Potentail Connections

#### SYNTAX

<pre><code> Get-HPOVPowerPotentialDeviceConnection [-powerDevice] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain a collection of potential managed and unmanaged device power connections for the provided power device resoruce.  The returned value(s) will include the potential power connections that can be manually associated when not using iPDU devices.

#### PARAMETERS


`-powerDevice <Object>`

	Aliases [-uri, -name] 

 The name of the power device resource.  Can provide Name, URI or Object. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>1</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Potential managed/unmanaged device Power Delivery Device connection object.
 <p>

#### OUTPUTS
_**System.Array**_
 <p> Collection of matching potential power device connection objects.
 <p>
#### RELATED LINKS

* [Get-HPOVPowerDevice] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVPowerDevice) 
* [Add-HPOVPowerDevice] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVPowerDevice) 
* [Remove-HPOVPowerDevice] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVPowerDevice)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $powerDevices = Get-HPOVPowerDevice

</pre>
Return all the power devices managed by this appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVPowerDevice "mPDU_A" | Get-HPOVPowerPotentialDeviceConnection

</pre>
Return the potential power device connections for the "mPDU_A" power delivery device.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVPowerPotentialDeviceConnection "mPDU_A"

</pre>
Return the potential power device connections for the "mPDU_A" power delivery device.

            
            

***
<div align=right><a href="#Top">Top</a></div>



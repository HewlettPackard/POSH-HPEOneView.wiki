<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVPowerDevice

#### SYNOPSIS

Retrieve Power Device (iPDU) resource(s).

#### SYNTAX

<pre><code> Get-HPOVPowerDevice [[-Name] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain a collection of power device resources which have the specified name, and display the information about the power device.

#### PARAMETERS


`-Name [<String>]`

	The name of the power device resource to be returned.  All power device resources will be returned if omitted. 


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
<td>1</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ApplianceConnection [<Object>]`

	Aliases [-Appliance] 

  
 Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). 
  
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
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this Cmdlet.**_
 <p> <p>

#### OUTPUTS
_**HPOneView.PowerDeliveryDevice [System.Management.Automation.PSCustomObject]**_
 <p> The matching power device resources.
 <p> _**System.Array**_
 <p> The matching power device resources.
 <p>
#### RELATED LINKS

* [Add-HPOVPowerDevice] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVPowerDevice) 
* [Remove-HPOVPowerDevice] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVPowerDevice)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $powerDevices = Get-HPOVPowerDevice

</pre>
Return all the power devices managed by this appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $powerDeviceA = Get-HPOVPowerDevice "iPDU_A"

</pre>
Return the power device resource with name "iPDU_A".

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVPowerDevice

#### SYNOPSIS

Retrieve Power Device (iPDU) resource(s).

#### SYNTAX

<pre><code> Get-HPOVPowerDevice [[-name] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain a collection of power device resources which have the specified name, and display the information about the power device.

#### PARAMETERS


`-name [<String>]`

	The name of the power device resource to be returned.  All power device resources will be returned if omitted. 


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
<td>1</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Array**_
 <p> The matching power device resources.
 <p>
#### RELATED LINKS

* [Add-HPOVPowerDevice] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVPowerDevice) 
* [Remove-HPOVPowerDevice] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVPowerDevice)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $powerDevices = Get-HPOVPowerDevice

</pre>
Return all the power devices managed by this appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $powerDeviceA = Get-HPOVPowerDevice "iPDU_A"

</pre>
Return the power device resource with name "iPDU_A".

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVPowerDevice

#### SYNOPSIS

Retrieve Power Device (iPDU) resource(s).

#### SYNTAX

<pre><code> Get-HPOVPowerDevice [[-name] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain a collection of power device resources which have the specified name, and display the information about the power device.

#### PARAMETERS


`-name [<String>]`

	The name of the power device resource to be returned.  All power device resources will be returned if omitted. 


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
<td>1</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Array**_
 <p> The matching power device resources.
 <p>
#### RELATED LINKS

* [Add-HPOVPowerDevice] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVPowerDevice) 
* [Remove-HPOVPowerDevice] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVPowerDevice)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $powerDevices = Get-HPOVPowerDevice

</pre>
Return all the power devices managed by this appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $powerDeviceA = Get-HPOVPowerDevice "iPDU_A"

</pre>
Return the power device resource with name "iPDU_A".

            
            

***
<div align=right><a href="#Top">Top</a></div>



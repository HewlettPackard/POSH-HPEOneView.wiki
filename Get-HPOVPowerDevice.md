<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Get-HPOVPowerDevice

#### SYNOPSIS

Retrieve Power Device (iPDU) resource(s).

#### SYNTAX
<pre><code>
Get-HPOVPowerDevice [[-name] &lt;String&gt;] [&lt;CommonParameters&gt;]
</code></pre>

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

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Array_

    The matching power device resources.

    

#### RELATED LINKS

* [Add-HPOVPowerDevice] (https://github.com/HewlettPackard/POSH-HPOneView/Add-HPOVPowerDevice) 
* [Remove-HPOVPowerDevice] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVPowerDevice)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $powerDevices = Get-HPOVPowerDevice

</pre></code>
Return all the power devices managed by this appliance.
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $powerDeviceA = Get-HPOVPowerDevice "iPDU_A"

</pre></code>
Return the power device resource with name "iPDU_A".

            
            
***
<div align=right><a href="#Top">Top</a></div>


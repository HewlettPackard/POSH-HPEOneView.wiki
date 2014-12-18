
<a name="top"></a>

#### <a href="#110">Library Version 1.10</a>
#### <a href="#120">Library Version 1.20</a>

<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVApplianceNetworkConfig

#### SYNOPSIS

Retrieves the configuration of the primary NIC of the appliance

#### SYNTAX

<pre><code>Get-HPOVApplianceNetworkConfig [[-exportFile] &lt;String&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Retrieves the configuration parameters of the primary network interface on the appliance, which can be captured into a customer object for further operation, or captured to a text file in json format.

#### PARAMETERS

`-exportFile [<String>]`

Aliases [-x, -export] 

 Optional.  Path and file name to export the resulting command output in json format. 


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

_System.Management.Automation.PSCustomObject_

A collection object containing the properties and values of the primary network interface of the appliance.


#### RELATED LINKS

* [Set-HPOVApplianceNetworkConfig] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVApplianceNetworkConfig)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVApplianceNetworkConfig

</pre>
Outputs the configuration of the primary network interface to standard output.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $myAppNetConfig = Get-HPOVApplianceNetworkConfig

</pre>
Outputs the configuration of the primary network interface of the appliance to the object variable $myAppNetConfig
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVApplianceNetworkConfig -exportFile "c:\myApplianceConfig\applianceNetworkConfig.json"

</pre>
Outputs the configuration of the primary network interface of the appliance to the file applianceNetworkConfig.json

            
            
***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVApplianceNetworkConfig

#### SYNOPSIS

Retrieves the configuration of the primary NIC of the appliance

#### SYNTAX

<pre><code>Get-HPOVApplianceNetworkConfig [[-exportFile] &lt;String&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Retrieves the configuration parameters of the primary network interface on the appliance, which can be captured into a customer object for further operation, or captured to a text file in json format.

#### PARAMETERS

`-exportFile [<String>]`

Aliases [-x, -export] 

 Optional.  Path and file name to export the resulting command output in json format. 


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

_System.Management.Automation.PSCustomObject_

A collection object containing the properties and values of the primary network interface of the appliance.


#### RELATED LINKS

* [Set-HPOVApplianceNetworkConfig] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVApplianceNetworkConfig)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVApplianceNetworkConfig

</pre>
Outputs the configuration of the primary network interface to standard output.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $myAppNetConfig = Get-HPOVApplianceNetworkConfig

</pre>
Outputs the configuration of the primary network interface of the appliance to the object variable $myAppNetConfig
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVApplianceNetworkConfig -exportFile "c:\myApplianceConfig\applianceNetworkConfig.json"

</pre>
Outputs the configuration of the primary network interface of the appliance to the file applianceNetworkConfig.json

            
            
***
<div align=right><a href="#Top">Top</a></div>



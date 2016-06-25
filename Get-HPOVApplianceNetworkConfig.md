<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVApplianceNetworkConfig

#### SYNOPSIS

Retrieves the configuration of the primary NIC of the appliance

#### SYNTAX

<pre><code> Get-HPOVApplianceNetworkConfig [[-Location] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Retrieves the configuration parameters of the primary network interface on the appliance, which can be captured into a customer object for further operation, or captured to a text file in json format.

#### PARAMETERS


`-Location [<String>]`

	Aliases [-x, -export, -exportFile] 

 The file system location where to export the appliance configuration to a JSON file. 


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
  
 Default Value: ${Global:ConnectSessions} | ? Default 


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
<td>2</td></tr>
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
_**HPOneView.Appliance.ApplianceServerConfiguration [System.Management.Automation.PSCustomObject]**_
 <p> A collection object containing the properties and values of the primary network interface of the appliance.
 <p> _**HPOneView.Appliance.ApplianceServerConfiguration.ApplianceNetworks [System.Management.Automation.PSCustomObject]**_
 <p> The applianceNetworks property will display the appliance Networking in either a Format-Table (default) or Format-List view.
 <p>
#### RELATED LINKS

* [Set-HPOVApplianceNetworkConfig] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVApplianceNetworkConfig)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVApplianceNetworkConfig
Hostname         IPv4Type IPv4Address    IPv4DNS                      IPv6Type    IPv6Address IPv6DNS
--------         -------- -----------    -------                      --------    ----------- -------
hpov1.domain.com STATIC   172.20.51.4\24 {172.20.10.41, 172.20.10.42} UNCONFIGURE             {}
hpov2.domain.com STATIC   172.20.52.4\24 {172.20.10.41, 172.20.10.42} UNCONFIGURE             {}


</pre>
Outputs the configuration of the primary network interface to standard output.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVApplianceNetworkConfig -Appliance hpov1.domain.com | fl
Hostname    : hpov1.domain.com 
IPv4Type    : STATIC
IPv4Address : 172.20.51.4
IPv4Mask    : 255.255.255.0
IPv4Gateway : 172.20.51.1
IPv4DNS     : {172.20.10.41, 172.20.10.42}
IPv6Type    : UNCONFIGURE
IPv6Address :
IPv6Mask    :
IPv6Gateway :
IPv6DNS     : {}


</pre>
Outputs the configuration of the primary network interface and pipe to Format-List for more information about the network configuration.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $myAppNetConfig = Get-HPOVApplianceNetworkConfig -Appliance hpov1.domain.com

</pre>
Outputs the configuration of the primary network interface of the appliance to the object variable $myAppNetConfig
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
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

<pre><code> Get-HPOVApplianceNetworkConfig [[-exportFile] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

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
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**HPOneView.Appliance.ApplianceServerConfiguration [System.Management.Automation.PSCustomObject]**_
 <p> A collection object containing the properties and values of the primary network interface of the appliance.
 <p> _**HPOneView.Appliance.ApplianceServerConfiguration.ApplianceNetworks [System.Management.Automation.PSCustomObject]**_
 <p> The applianceNetworks property will display the appliance Networking in either a Format-Table (default) or Format-List view.
 <p>
#### RELATED LINKS

* [Set-HPOVApplianceNetworkConfig] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVApplianceNetworkConfig)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVApplianceNetworkConfig
Hostname        IPv4Type IPv4Address    IPv4DNS                      IPv6Type    IPv6Address IPv6DNS
--------        -------- -----------    -------                      --------    ----------- -------
hpov.domain.com STATIC   172.20.51.4\24 {172.20.10.41, 172.20.10.42} UNCONFIGURE             {}


</pre>
Outputs the configuration of the primary network interface to standard output.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVApplianceNetworkConfig | fl
Hostname    : hpov.domain.com 
IPv4Type    : STATIC
IPv4Address : 172.20.51.4
IPv4Mask    : 255.255.255.0
IPv4Gateway : 172.20.51.1
IPv4DNS     : {172.20.10.41, 172.20.10.42}
IPv6Type    : UNCONFIGURE
IPv6Address :
IPv6Mask    :
IPv6Gateway :
IPv6DNS     : {}


</pre>
Outputs the configuration of the primary network interface and pipe to Format-List for more information about the network configuration.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $myAppNetConfig = Get-HPOVApplianceNetworkConfig

</pre>
Outputs the configuration of the primary network interface of the appliance to the object variable $myAppNetConfig
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVApplianceNetworkConfig -exportFile "c:\myApplianceConfig\applianceNetworkConfig.json"

</pre>
Outputs the configuration of the primary network interface of the appliance to the file applianceNetworkConfig.json

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVApplianceNetworkConfig

#### SYNOPSIS

Retrieves the configuration of the primary NIC of the appliance

#### SYNTAX

<pre><code> Get-HPOVApplianceNetworkConfig [[-exportFile] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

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
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> A collection object containing the properties and values of the primary network interface of the appliance.
 <p>
#### RELATED LINKS

* [Set-HPOVApplianceNetworkConfig] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVApplianceNetworkConfig)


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



<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Set-HPOVApplianceNetworkConfig

#### SYNOPSIS

Update Appliance Date/Time Configuration.

#### SYNTAX

<pre><code> Set-HPOVApplianceNetworkConfig [[-Hostname] &lt;String&gt;] [[-IPv4Type] &lt;String&gt;] [[-IPv4Addr] &lt;String&gt;] [[-IPv4Subnet] &lt;String&gt;] [[-IPv4Gateway] &lt;String&gt;] [[-IPv6Type] &lt;String&gt;] [[-IPv6Addr] &lt;String&gt;] [[-IPv6Subnet] &lt;String&gt;] [[-IPv6Gateway] &lt;String&gt;] [[-OverrideIPv4DhcpDns] &lt;SwitchParameter&gt;] [[-OverrideIPv6DhcpDns] &lt;SwitchParameter&gt;] [[-DomainName] &lt;String&gt;] [[-SearchDomains] &lt;Array&gt;] [[-IPv4nameServers] &lt;Array&gt;] [[-IPv6nameServers] &lt;Array&gt;] [[-NtpServers] &lt;Array&gt;] [-ApplianceConnection] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVApplianceNetworkConfig [-Device] &lt;String&gt; [-InterfaceName] &lt;String&gt; [-Hostname] &lt;String&gt; [[-IPv4Type] &lt;String&gt;] [[-IPv4Addr] &lt;String&gt;] [[-IPv4Subnet] &lt;String&gt;] [[-IPv4Gateway] &lt;String&gt;] [[-IPv6Type] &lt;String&gt;] [[-IPv6Addr] &lt;String&gt;] [[-IPv6Subnet] &lt;String&gt;] [[-IPv6Gateway] &lt;String&gt;] [[-OverrideIPv4DhcpDns] &lt;SwitchParameter&gt;] [[-OverrideIPv6DhcpDns] &lt;SwitchParameter&gt;] [[-DomainName] &lt;String&gt;] [[-SearchDomains] &lt;Array&gt;] [[-IPv4nameServers] &lt;Array&gt;] [[-IPv6nameServers] &lt;Array&gt;] [[-NtpServers] &lt;Array&gt;] [-ApplianceConnection] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVApplianceNetworkConfig [-importFile] &lt;Object&gt; [-ApplianceConnection] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Updates any or all configuration parameters for the primary network interface on the appliance. All parameters are  Current settings will be retained for any parameters NOT specified.

#### PARAMETERS


`-Device <String>`

	Name of the Ethernet device to be configured. Not applicable when configuring the primary Appliance network interface.  Ex. eth1, eth2 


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
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-InterfaceName <String>`

	Name that describes the usage of the interface. Valid values are Management or Deployment. Not applicable when configuring the primary Appliance network interface. 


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
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Hostname [<String>]`

	Fully-qualified hostname for the appliance 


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


`-IPv4Type [<String>]`

	"DHCP", "STATIC" or "UNCONFIGURE" 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-IPv4Addr [<String>]`

	"www.xxx.yyy.zzz" (leave blank for DHCP) 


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
<td>3</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-IPv4Subnet [<String>]`

	"www.xxx.yyy.zzz" (leave blank for DHCP) 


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
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-IPv4Gateway [<String>]`

	"www.xxx.yyy.zzz" (leave blank for DHCP) 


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
<td>5</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-IPv6Type [<String>]`

	"DHCP", "STATIC" or "UNCONFIGURE" 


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
<td>6</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-IPv6Addr [<String>]`

	"ssss:tttt:uuuu:vvvv:wwww:xxxx:yyyy:zzzz" (leave blank for DHCP) 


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
<td>7</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-IPv6Subnet [<String>]`

	"ffff:ffff:ffff:ffff:0:0:0:0" (leave blank for DHCP) 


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
<td>8</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-IPv6Gateway [<String>]`

	"ssss:tttt:uuuu:vvvv:wwww:xxxx:yyyy:zzzz" (leave blank for DHCP) 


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
<td>9</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-OverrideIPv4DhcpDns [<SwitchParameter>]`

	Aliases [-overrideDhcpDns] 

 Switch to override DHCP provided DNS Servers 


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
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-OverrideIPv6DhcpDns [<SwitchParameter>]`

	Switch to override DHCPv6 provided DNS Servers 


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
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-DomainName [<String>]`

	DNS domain name for the appliance: "my.com" 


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
<td>10</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-SearchDomains [<Array>]`

	Array of DNS search domains: "my.com", "other.com" 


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
<td>11</td></tr>
<tr>
<td>Default value</td>
<td>@() </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-IPv4nameServers [<Array>]`

	Aliases [-nameServers] 

 Array of DNS servers: "www.xxx.yyy.zzz", "sss.ttt.uuu.vvv" 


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
<td>12</td></tr>
<tr>
<td>Default value</td>
<td>@() </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-IPv6nameServers [<Array>]`

	Array of DNS servers: "fe80::200:f8ff:fe21:67cf", "fe80::200:f8ff:fe21:89cb" 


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
<td>13</td></tr>
<tr>
<td>Default value</td>
<td>@() </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-NtpServers [<Array>]`

	This parameter is deprecated.  Please use the Set-HPOVApplianceDateTime Cmdlet. 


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
<td>14</td></tr>
<tr>
<td>Default value</td>
<td>@() </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-importFile <Object>`

	Aliases [-i, -import] 

  File containing JSON formatted input values for the appliance network configuration parameters. 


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
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ApplianceConnection <Object>`

	Aliases [-Appliance] 

  
 Specify one HPOneView.Appliance.Connection object or Name property value. 
  
 Default Value: ${Global:ConnectSessions} | ? Default 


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
_**System.Management.Automation.PSCustomObject**_
 <p> Final Task status (for asynchronous appliance config).
 <p>
#### RELATED LINKS

* [Get-HPOVApplianceNetworkConfig] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceNetworkConfig) 
* [Get-HPOVApplianceDateTime] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceDateTime) 
* [Set-HPOVApplianceDateTime] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVApplianceDateTime)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Set-HPOVApplianceNetworkConfig -hostname "appliance1.my.com" -ipv4Type "DHCP" -ipv6Type "UNCONFIGURE" -domainName "my.com"

</pre>
This example passes in updated values to set for the appliance networking configuration.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Set-HPOVApplianceNetworkConfig -importFile "c:\myNetworkInput.json" -ApplianceConnection $Connection1

</pre>
This example passes the name of an input file containing JSON formatted properties and values for the appliance network configuration.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Set-HPOVApplianceNetworkConfig

#### SYNOPSIS

Updates the configuration parameters for the primary network interface on the appliance.

#### SYNTAX

<pre><code> Set-HPOVApplianceNetworkConfig [[-hostname] &lt;String&gt;] [[-ipv4Type] &lt;String&gt;] [[-ipv4Addr] &lt;String&gt;] [[-ipv4Subnet] &lt;String&gt;] [[-ipv4Gateway] &lt;String&gt;] [[-ipv6Type] &lt;String&gt;] [[-ipv6Addr] &lt;String&gt;] [[-ipv6Subnet] &lt;String&gt;] [[-ipv6Gateway] &lt;String&gt;] [[-overrideIpv4DhcpDns] &lt;SwitchParameter&gt;] [[-overrideIpv6DhcpDns] &lt;SwitchParameter&gt;] [[-domainName] &lt;String&gt;] [[-searchDomains] &lt;Array&gt;] [[-ipV4nameServers] &lt;Array&gt;] [[-ipV6nameServers] &lt;Array&gt;] [[-ntpServers] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVApplianceNetworkConfig [-device] &lt;String&gt; [-interfaceName] &lt;String&gt; [-hostname] &lt;String&gt; [[-ipv4Type] &lt;String&gt;] [[-ipv4Addr] &lt;String&gt;] [[-ipv4Subnet] &lt;String&gt;] [[-ipv4Gateway] &lt;String&gt;] [[-ipv6Type] &lt;String&gt;] [[-ipv6Addr] &lt;String&gt;] [[-ipv6Subnet] &lt;String&gt;] [[-ipv6Gateway] &lt;String&gt;] [[-overrideIpv4DhcpDns] &lt;SwitchParameter&gt;] [[-overrideIpv6DhcpDns] &lt;SwitchParameter&gt;] [[-domainName] &lt;String&gt;] [[-searchDomains] &lt;Array&gt;] [[-ipV4nameServers] &lt;Array&gt;] [[-ipV6nameServers] &lt;Array&gt;] [[-ntpServers] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVApplianceNetworkConfig [-importFile] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Updates any or all configuration parameters for the primary network interface on the appliance. All parameters are optional.  Current settings will be retained for any parameters NOT specified.

#### PARAMETERS


`-device <String>`

	Name of the Ethernet device to be configured. Not applicable when configuring the primary Appliance network interface.  Ex. eth1, eth2 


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
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-interfaceName <String>`

	Name that describes the usage of the interface. Valid values are Management or Deployment. Not applicable when configuring the primary Appliance network interface. 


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
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-hostname [<String>]`

	Fully-qualified hostname for the appliance 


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


`-ipv4Type [<String>]`

	"DHCP", "STATIC" or "UNCONFIGURE" 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ipv4Addr [<String>]`

	"www.xxx.yyy.zzz" (leave blank for DHCP) 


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
<td>3</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ipv4Subnet [<String>]`

	"www.xxx.yyy.zzz" (leave blank for DHCP) 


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
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ipv4Gateway [<String>]`

	"www.xxx.yyy.zzz" (leave blank for DHCP) 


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
<td>5</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ipv6Type [<String>]`

	"DHCP", "STATIC" or "UNCONFIGURE" 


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
<td>6</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ipv6Addr [<String>]`

	 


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
<td>7</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ipv6Subnet [<String>]`

	"ffff:ffff:ffff:ffff:0:0:0:0" (leave blank for DHCP) 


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
<td>8</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ipv6Gateway [<String>]`

	"ssss:tttt:uuuu:vvvv:wwww:xxxx:yyyy:zzzz" (leave blank for DHCP) 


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
<td>9</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-overrideIpv4DhcpDns [<SwitchParameter>]`

	Aliases [-overrideDhcpDns] 

 Switch to override DHCP provided DNS Servers 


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
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-overrideIpv6DhcpDns [<SwitchParameter>]`

	Switch to override DHCPv6 provided DNS Servers 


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
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-domainName [<String>]`

	DNS domain name for the appliance: "my.com" 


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
<td>10</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-searchDomains [<Array>]`

	Array of DNS search domains: "my.com", "other.com" 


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
<td>11</td></tr>
<tr>
<td>Default value</td>
<td>@() </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ipV4nameServers [<Array>]`

	Aliases [-nameServers] 

 Array of DNS servers: "www.xxx.yyy.zzz", "sss.ttt.uuu.vvv" 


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
<td>12</td></tr>
<tr>
<td>Default value</td>
<td>@() </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ipV6nameServers [<Array>]`

	Array of DNS servers: "fe80::200:f8ff:fe21:67cf", "fe80::200:f8ff:fe21:89cb" 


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
<td>13</td></tr>
<tr>
<td>Default value</td>
<td>@() </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ntpServers [<Array>]`

	Array of NTP servers: "ntp.local.com", "backup.ntp.com" 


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
<td>14</td></tr>
<tr>
<td>Default value</td>
<td>@() </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-importFile <Object>`

	 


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
<td>named</td></tr>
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
 <p> Final Task status (for asynchronous appliance config).
 <p>
#### RELATED LINKS

* [Get-HPOVApplianceNetworkConfig] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceNetworkConfig)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Set-HPOVApplianceNetworkConfig -hostname "appliance1.my.com" -ipv4Type "DHCP" -ipv6Type "UNCONFIGURE" -domainName "my.com"

</pre>
This example passes in updated values to set for the appliance networking configuration.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Set-HPOVApplianceNetworkConfig -importFile "c:\myNetworkInput.json"

</pre>
This example passes the name of an input file containing JSON formatted properties and values for the appliance network configuration.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Set-HPOVApplianceNetworkConfig

#### SYNOPSIS

Updates the configuration parameters for the primary network interface on the appliance.

#### SYNTAX

<pre><code> Set-HPOVApplianceNetworkConfig [[-hostname] &lt;String&gt;] [[-ipv4Type] &lt;String&gt;] [[-ipv4Addr] &lt;String&gt;] [[-ipv4Subnet] &lt;String&gt;] [[-ipv4Gateway] &lt;String&gt;] [[-ipv6Type] &lt;String&gt;] [[-ipv6Addr] &lt;String&gt;] [[-ipv6Subnet] &lt;String&gt;] [[-ipv6Gateway] &lt;String&gt;] [[-overrideIpv4DhcpDns] &lt;SwitchParameter&gt;] [[-overrideIpv6DhcpDns] &lt;SwitchParameter&gt;] [[-domainName] &lt;String&gt;] [[-searchDomains] &lt;Array&gt;] [[-ipV4nameServers] &lt;Array&gt;] [[-ipV6nameServers] &lt;Array&gt;] [[-ntpServers] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVApplianceNetworkConfig [-device] &lt;String&gt; [-interfaceName] &lt;String&gt; [-hostname] &lt;String&gt; [[-ipv4Type] &lt;String&gt;] [[-ipv4Addr] &lt;String&gt;] [[-ipv4Subnet] &lt;String&gt;] [[-ipv4Gateway] &lt;String&gt;] [[-ipv6Type] &lt;String&gt;] [[-ipv6Addr] &lt;String&gt;] [[-ipv6Subnet] &lt;String&gt;] [[-ipv6Gateway] &lt;String&gt;] [[-overrideIpv4DhcpDns] &lt;SwitchParameter&gt;] [[-overrideIpv6DhcpDns] &lt;SwitchParameter&gt;] [[-domainName] &lt;String&gt;] [[-searchDomains] &lt;Array&gt;] [[-ipV4nameServers] &lt;Array&gt;] [[-ipV6nameServers] &lt;Array&gt;] [[-ntpServers] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVApplianceNetworkConfig [-importFile] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Updates any or all configuration parameters for the primary network interface on the appliance. All parameters are optional.  Current settings will be retained for any parameters NOT specified.

#### PARAMETERS


`-device <String>`

	Name of the Ethernet device to be configured. Not applicable when configuring the primary Appliance network interface.  Ex. eth1, eth2 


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
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-interfaceName <String>`

	Name that describes the usage of the interface. Valid values are Management or Deployment. Not applicable when configuring the primary Appliance network interface. 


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
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-hostname [<String>]`

	Fully-qualified hostname for the appliance 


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


`-ipv4Type [<String>]`

	"DHCP", "STATIC" or "UNCONFIGURE" 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ipv4Addr [<String>]`

	"www.xxx.yyy.zzz" (leave blank for DHCP) 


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
<td>3</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ipv4Subnet [<String>]`

	"www.xxx.yyy.zzz" (leave blank for DHCP) 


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
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ipv4Gateway [<String>]`

	"www.xxx.yyy.zzz" (leave blank for DHCP) 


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
<td>5</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ipv6Type [<String>]`

	"DHCP", "STATIC" or "UNCONFIGURE" 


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
<td>6</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ipv6Addr [<String>]`

	 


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
<td>7</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ipv6Subnet [<String>]`

	"ffff:ffff:ffff:ffff:0:0:0:0" (leave blank for DHCP) 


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
<td>8</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ipv6Gateway [<String>]`

	"ssss:tttt:uuuu:vvvv:wwww:xxxx:yyyy:zzzz" (leave blank for DHCP) 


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
<td>9</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-overrideIpv4DhcpDns [<SwitchParameter>]`

	Aliases [-overrideDhcpDns] 

 Switch to override DHCP provided DNS Servers 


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
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-overrideIpv6DhcpDns [<SwitchParameter>]`

	Switch to override DHCPv6 provided DNS Servers 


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
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-domainName [<String>]`

	DNS domain name for the appliance: "my.com" 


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
<td>10</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-searchDomains [<Array>]`

	Array of DNS search domains: "my.com", "other.com" 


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
<td>11</td></tr>
<tr>
<td>Default value</td>
<td>@() </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ipV4nameServers [<Array>]`

	Aliases [-nameServers] 

 Array of DNS servers: "www.xxx.yyy.zzz", "sss.ttt.uuu.vvv" 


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
<td>12</td></tr>
<tr>
<td>Default value</td>
<td>@() </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ipV6nameServers [<Array>]`

	Array of DNS servers: "fe80::200:f8ff:fe21:67cf", "fe80::200:f8ff:fe21:89cb" 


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
<td>13</td></tr>
<tr>
<td>Default value</td>
<td>@() </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ntpServers [<Array>]`

	Array of NTP servers: "ntp.local.com", "backup.ntp.com" 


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
<td>14</td></tr>
<tr>
<td>Default value</td>
<td>@() </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-importFile <Object>`

	 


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
<td>named</td></tr>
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
 <p> Final Task status (for asynchronous appliance config).
 <p>
#### RELATED LINKS

* [Get-HPOVApplianceNetworkConfig] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceNetworkConfig)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Set-HPOVApplianceNetworkConfig -hostname "appliance1.my.com" -ipv4Type "DHCP" -ipv6Type "UNCONFIGURE" -domainName "my.com"

</pre>
This example passes in updated values to set for the appliance networking configuration.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Set-HPOVApplianceNetworkConfig -importFile "c:\myNetworkInput.json"

</pre>
This example passes the name of an input file containing JSON formatted properties and values for the appliance network configuration.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="top"></a>
 <h4><a href="#4.10">Library Version 4.10</a></h4>
 <h4><a href="#4.00">Library Version 4.00</a></h4>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <a name="4.10"></a>

### <u>HPE OneView 4.10 Library</u>

## Set-HPOVApplianceNetworkConfig
<p>
Updates the configuration parameters for the primary network interface on the appliance.

### SYNTAX
<p>
<pre><code>Set-HPOVApplianceNetworkConfig [-Hostname] &lt;String&gt; [-IPv4Type] &lt;String&gt; [-IPv4Addr] &lt;IPAddress&gt; [-IPv4Subnet] &lt;String&gt; [-IPv4Gateway] &lt;IPAddress&gt; [-IPv6Type] &lt;String&gt; [-IPv6Addr] &lt;IPAddress&gt; [-IPv6Subnet] &lt;String&gt; [-IPv6Gateway] &lt;String&gt;[ [-OverrideIPv4DhcpDns] &lt;SwitchParameter&gt;][ [-OverrideIPv6DhcpDns] &lt;SwitchParameter&gt;] [-DomainName] &lt;String&gt; [-SearchDomains] &lt;Array&gt; [-IPv4NameServers] &lt;Array&gt; [-IPv6NameServers] &lt;Array&gt; [-NtpServers] &lt;Object&gt;[ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Set-HPOVApplianceNetworkConfig [-Hostname] &lt;String&gt; [-IPv4Addr] &lt;IPAddress&gt; [-IPv4Subnet] &lt;String&gt; [-IPv4Gateway] &lt;IPAddress&gt; [-ServiceIPv4Node1] &lt;IPAddress&gt; [-ServiceIPv4Node2] &lt;IPAddress&gt; [-IPv4Type] &lt;String&gt; [-IPv6Type] &lt;String&gt; [-IPv6Addr] &lt;IPAddress&gt; [-IPv6Subnet] &lt;String&gt; [-IPv6Gateway] &lt;String&gt;[ [-ServiceIPv6Node1] &lt;IPAddress&gt;][ [-ServiceIPv6Node2] &lt;IPAddress&gt;][ [-OverrideIPv4DhcpDns] &lt;SwitchParameter&gt;][ [-OverrideIPv6DhcpDns] &lt;SwitchParameter&gt;] [-DomainName] &lt;String&gt; [-SearchDomains] &lt;Array&gt; [-IPv4NameServers] &lt;Array&gt; [-IPv6NameServers] &lt;Array&gt;[ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Set-HPOVApplianceNetworkConfig [-importFile] &lt;Object&gt;[ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Updates any or all configuration parameters for the primary network interface on the appliance. All parameters are  Current settings will be retained for any parameters NOT specified.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -DomainName &lt;String&gt;<p>
DNS domain name for the appliance: "my.com"

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Hostname &lt;String&gt;<p>
Fully-qualified hostname for the appliance

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv4Addr &lt;IPAddress&gt;<p>
"www.xxx.yyy.zzz" (leave blank for DHCP)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv4Gateway &lt;IPAddress&gt;<p>
"www.xxx.yyy.zzz" (leave blank for DHCP)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv4NameServers &lt;Array&gt;<p>
Aliases [-nameServers]
Array of DNS servers: "www.xxx.yyy.zzz", "sss.ttt.uuu.vvv"

<table><tbody><tr><td>Aliases</td><td>nameServers</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv4Subnet &lt;String&gt;<p>
"www.xxx.yyy.zzz" (leave blank for DHCP)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv4Type &lt;String&gt;<p>
"DHCP", "STATIC" or "UNCONFIGURE"

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>STATIC</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv6Addr &lt;IPAddress&gt;<p>
"ssss:tttt:uuuu:vvvv:wwww:xxxx:yyyy:zzzz" (leave blank for DHCP)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv6Gateway &lt;String&gt;<p>
"ssss:tttt:uuuu:vvvv:wwww:xxxx:yyyy:zzzz" (leave blank for DHCP)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv6NameServers &lt;Array&gt;<p>
Array of DNS servers: "fe80::200:f8ff:fe21:67cf", "fe80::200:f8ff:fe21:89cb"

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv6Subnet &lt;String&gt;<p>
"ffff:ffff:ffff:ffff:0:0:0:0" (leave blank for DHCP)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv6Type &lt;String&gt;<p>
"DHCP", "STATIC" or "UNCONFIGURE"

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>UNCONFIGURE</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -NtpServers &lt;Object&gt;<p>
Deprecated parameter.  NTP Server configuration is now controlled in the Set-HPOVApplianceDateTime Cmdlet.  Please update your scripts accordingly.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -OverrideIPv4DhcpDns &lt;SwitchParameter&gt;<p>
Aliases [-overrideDhcpDns]
Switch to override DHCP provided DNS Servers

<table><tbody><tr><td>Aliases</td><td>overrideDhcpDns</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -OverrideIPv6DhcpDns &lt;SwitchParameter&gt;<p>
Switch to override DHCPv6 provided DNS Servers

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -SearchDomains &lt;Array&gt;<p>
Array of DNS search domains: "my.com", "other.com"

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ServiceIPv4Node1 &lt;IPAddress&gt;<p>
Reserved for Synergy.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ServiceIPv4Node2 &lt;IPAddress&gt;<p>
Reserved for Synergy.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ServiceIPv6Node1 &lt;IPAddress&gt;<p>
Reserved for Synergy.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ServiceIPv6Node2 &lt;IPAddress&gt;<p>
Reserved for Synergy.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -importFile &lt;Object&gt;<p>
Aliases [-i, -import]
 File containing JSON formatted input values for the appliance network configuration parameters.

<table><tbody><tr><td>Aliases</td><td>i, import</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_

 



### Return Values

_**System.Management.Automation.PSCustomObject**_

 

Final Task status (for asynchronous appliance config)



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Set-HPOVApplianceNetworkConfig -hostname "appliance1.my.com" -IPv4Type "DHCP" -IPv6Type "UNCONFIGURE" -domainName "my.com"
</pre>
This example passes in updated values to set for the appliance networking configuration.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
Set-HPOVApplianceNetworkConfig -importFile "c:\myNetworkInput.json"
</pre>
This example passes the name of an input file containing JSON formatted properties and values for the appliance network configuration.



### Related Links

* [Add-HPOVSmtpAlertEmailFilter](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSmtpAlertEmailFilter)
* [Clear-HPOVAlert](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Clear-HPOVAlert)
* [Enable-HPOVComposerHANode](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Enable-HPOVComposerHANode)
* [Get-HPOVAlert](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAlert)
* [Get-HPOVApplianceDateTime](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceDateTime)
* [Get-HPOVApplianceNetworkConfig](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceNetworkConfig)
* [Get-HPOVAuditLog](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAuditLog)
* [Get-HPOVAuditLogArchive](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAuditLogArchive)
* [Get-HPOVComposerNode](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVComposerNode)
* [Get-HPOVEulaStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEulaStatus)
* [Get-HPOVHealthStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVHealthStatus)
* [Get-HPOVLicense](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLicense)
* [Get-HPOVPendingUpdate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVPendingUpdate)
* [Get-HPOVScmbCertificates](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVScmbCertificates)
* [Get-HPOVSnmpReadCommunity](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSnmpReadCommunity)
* [Get-HPOVTask](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVTask)
* [Get-HPOVVersion](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVVersion)
* [Get-HPOVXApiVersion](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVXApiVersion)
* [Import-HPOVSslCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Import-HPOVSslCertificate)
* [Install-HPOVApplianceCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Install-HPOVApplianceCertificate)
* [Install-HPOVUpdate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Install-HPOVUpdate)
* [New-HPOVApplianceCsr](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceCsr)
* [New-HPOVApplianceSelfSignedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceSelfSignedCertificate)
* [New-HPOVLicense](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLicense)
* [New-HPOVSupportDump](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVSupportDump)
* [Ping-HPOVAddress](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Ping-HPOVAddress)
* [Remove-HPOVLicense](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLicense)
* [Remove-HPOVPendingUpdate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVPendingUpdate)
* [Remove-HPOVStandbyComposerNode](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStandbyComposerNode)
* [Restart-HPOVAppliance](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Restart-HPOVAppliance)
* [Set-HPOVAlert](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVAlert)
* [Set-HPOVApplianceDateTime](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVApplianceDateTime)
* [Set-HPOVSMTPConfig](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSMTPConfig)
* [Set-HPOVSnmpReadCommunity](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSnmpReadCommunity)
* [Stop-HPOVAppliance](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Stop-HPOVAppliance)
* [Remove-HPOVScmbCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVScmbCertificate)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="4.00"></a>

### <u>HPE OneView 4.00 Library</u>

## Set-HPOVApplianceNetworkConfig
<p>
Updates the configuration parameters for the primary network interface on the appliance.

### SYNTAX
<p>
<pre><code>Set-HPOVApplianceNetworkConfig [-Hostname] &lt;String&gt; [-IPv4Type] &lt;String&gt; [-IPv4Addr] &lt;IPAddress&gt; [-IPv4Subnet] &lt;String&gt; [-IPv4Gateway] &lt;IPAddress&gt; [-IPv6Type] &lt;String&gt; [-IPv6Addr] &lt;IPAddress&gt; [-IPv6Subnet] &lt;String&gt; [-IPv6Gateway] &lt;String&gt;[ [-OverrideIPv4DhcpDns] &lt;SwitchParameter&gt;][ [-OverrideIPv6DhcpDns] &lt;SwitchParameter&gt;] [-DomainName] &lt;String&gt; [-SearchDomains] &lt;Array&gt; [-IPv4NameServers] &lt;Array&gt; [-IPv6NameServers] &lt;Array&gt; [-NtpServers] &lt;Object&gt;[ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Set-HPOVApplianceNetworkConfig [-Hostname] &lt;String&gt; [-IPv4Addr] &lt;IPAddress&gt; [-IPv4Subnet] &lt;String&gt; [-IPv4Gateway] &lt;IPAddress&gt; [-ServiceIPv4Node1] &lt;IPAddress&gt; [-ServiceIPv4Node2] &lt;IPAddress&gt; [-IPv4Type] &lt;String&gt; [-IPv6Type] &lt;String&gt; [-IPv6Addr] &lt;IPAddress&gt; [-IPv6Subnet] &lt;String&gt; [-IPv6Gateway] &lt;String&gt;[ [-ServiceIPv6Node1] &lt;IPAddress&gt;][ [-ServiceIPv6Node2] &lt;IPAddress&gt;][ [-OverrideIPv4DhcpDns] &lt;SwitchParameter&gt;][ [-OverrideIPv6DhcpDns] &lt;SwitchParameter&gt;] [-DomainName] &lt;String&gt; [-SearchDomains] &lt;Array&gt; [-IPv4NameServers] &lt;Array&gt; [-IPv6NameServers] &lt;Array&gt;[ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Set-HPOVApplianceNetworkConfig [-importFile] &lt;Object&gt;[ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Updates any or all configuration parameters for the primary network interface on the appliance. All parameters are  Current settings will be retained for any parameters NOT specified.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -DomainName &lt;String&gt;<p>
DNS domain name for the appliance: "my.com"

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Hostname &lt;String&gt;<p>
Fully-qualified hostname for the appliance

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv4Addr &lt;IPAddress&gt;<p>
"www.xxx.yyy.zzz" (leave blank for DHCP)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv4Gateway &lt;IPAddress&gt;<p>
"www.xxx.yyy.zzz" (leave blank for DHCP)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv4NameServers &lt;Array&gt;<p>
Aliases [-nameServers]
Array of DNS servers: "www.xxx.yyy.zzz", "sss.ttt.uuu.vvv"

<table><tbody><tr><td>Aliases</td><td>nameServers</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv4Subnet &lt;String&gt;<p>
"www.xxx.yyy.zzz" (leave blank for DHCP)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv4Type &lt;String&gt;<p>
"DHCP", "STATIC" or "UNCONFIGURE"

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>STATIC</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv6Addr &lt;IPAddress&gt;<p>
"ssss:tttt:uuuu:vvvv:wwww:xxxx:yyyy:zzzz" (leave blank for DHCP)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv6Gateway &lt;String&gt;<p>
"ssss:tttt:uuuu:vvvv:wwww:xxxx:yyyy:zzzz" (leave blank for DHCP)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv6NameServers &lt;Array&gt;<p>
Array of DNS servers: "fe80::200:f8ff:fe21:67cf", "fe80::200:f8ff:fe21:89cb"

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv6Subnet &lt;String&gt;<p>
"ffff:ffff:ffff:ffff:0:0:0:0" (leave blank for DHCP)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv6Type &lt;String&gt;<p>
"DHCP", "STATIC" or "UNCONFIGURE"

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>UNCONFIGURE</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -NtpServers &lt;Object&gt;<p>
Deprecated parameter.  NTP Server configuration is now controlled in the Set-HPOVApplianceDateTime Cmdlet.  Please update your scripts accordingly.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -OverrideIPv4DhcpDns &lt;SwitchParameter&gt;<p>
Aliases [-overrideDhcpDns]
Switch to override DHCP provided DNS Servers

<table><tbody><tr><td>Aliases</td><td>overrideDhcpDns</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -OverrideIPv6DhcpDns &lt;SwitchParameter&gt;<p>
Switch to override DHCPv6 provided DNS Servers

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -SearchDomains &lt;Array&gt;<p>
Array of DNS search domains: "my.com", "other.com"

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ServiceIPv4Node1 &lt;IPAddress&gt;<p>
Reserved for Synergy.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ServiceIPv4Node2 &lt;IPAddress&gt;<p>
Reserved for Synergy.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ServiceIPv6Node1 &lt;IPAddress&gt;<p>
Reserved for Synergy.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ServiceIPv6Node2 &lt;IPAddress&gt;<p>
Reserved for Synergy.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -importFile &lt;Object&gt;<p>
Aliases [-i, -import]
 File containing JSON formatted input values for the appliance network configuration parameters.

<table><tbody><tr><td>Aliases</td><td>i, import</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_

 



### Return Values

_**System.Management.Automation.PSCustomObject**_

 

Final Task status (for asynchronous appliance config)



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Set-HPOVApplianceNetworkConfig -hostname "appliance1.my.com" -IPv4Type "DHCP" -IPv6Type "UNCONFIGURE" -domainName "my.com"
</pre>
This example passes in updated values to set for the appliance networking configuration.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
Set-HPOVApplianceNetworkConfig -importFile "c:\myNetworkInput.json"
</pre>
This example passes the name of an input file containing JSON formatted properties and values for the appliance network configuration.



### Related Links

* [Get-HPOVApplianceNetworkConfig](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceNetworkConfig)
* [Get-HPOVApplianceDateTime](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceDateTime)
* [Add-HPOVApplianceTrustedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVApplianceTrustedCertificate)
* [Get-HPOVApplianceTrustedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceTrustedCertificate)
* [Remove-HPOVApplianceTrustedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVApplianceTrustedCertificate)
* [New-HPOVApplianceCsr](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceCsr)
* [Install-HPOVApplianceCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Install-HPOVApplianceCertificate)
* [Get-HPOVApplianceNetworkConfig](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceNetworkConfig)
* [Restart-HPOVAppliance](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Restart-HPOVAppliance)
* [Stop-HPOVAppliance](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Stop-HPOVAppliance)
* [Get-HPOVApplianceNetworkConfig](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceNetworkConfig)
* [Restart-HPOVAppliance](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Restart-HPOVAppliance)
* [Stop-HPOVAppliance](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Stop-HPOVAppliance)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Set-HPOVApplianceNetworkConfig
<p>
Updates the configuration parameters for the primary network interface on the appliance.

### SYNTAX
<p>
<pre><code>Set-HPOVApplianceNetworkConfig [-Hostname] &lt;String&gt; [-IPv4Type] &lt;String&gt; [-IPv4Addr] &lt;IPAddress&gt; [-IPv4Subnet] &lt;String&gt; [-IPv4Gateway] &lt;IPAddress&gt; [-IPv6Type] &lt;String&gt; [-IPv6Addr] &lt;IPAddress&gt; [-IPv6Subnet] &lt;String&gt; [-IPv6Gateway] &lt;String&gt;[ [-OverrideIPv4DhcpDns] &lt;SwitchParameter&gt;][ [-OverrideIPv6DhcpDns] &lt;SwitchParameter&gt;] [-DomainName] &lt;String&gt; [-SearchDomains] &lt;Array&gt; [-IPv4NameServers] &lt;Array&gt; [-IPv6NameServers] &lt;Array&gt; [-NtpServers] &lt;Object&gt;[ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Set-HPOVApplianceNetworkConfig [-Hostname] &lt;String&gt; [-IPv4Addr] &lt;IPAddress&gt; [-IPv4Subnet] &lt;String&gt; [-IPv4Gateway] &lt;IPAddress&gt; [-ServiceIPv4Node1] &lt;IPAddress&gt; [-ServiceIPv4Node2] &lt;IPAddress&gt; [-IPv4Type] &lt;String&gt; [-IPv6Type] &lt;String&gt; [-IPv6Addr] &lt;IPAddress&gt; [-IPv6Subnet] &lt;String&gt; [-IPv6Gateway] &lt;String&gt;[ [-ServiceIPv6Node1] &lt;IPAddress&gt;][ [-ServiceIPv6Node2] &lt;IPAddress&gt;][ [-OverrideIPv4DhcpDns] &lt;SwitchParameter&gt;][ [-OverrideIPv6DhcpDns] &lt;SwitchParameter&gt;] [-DomainName] &lt;String&gt; [-SearchDomains] &lt;Array&gt; [-IPv4NameServers] &lt;Array&gt; [-IPv6NameServers] &lt;Array&gt;[ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Set-HPOVApplianceNetworkConfig [-importFile] &lt;Object&gt;[ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Updates any or all configuration parameters for the primary network interface on the appliance. All parameters are  Current settings will be retained for any parameters NOT specified.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -DomainName &lt;String&gt;<p>
DNS domain name for the appliance: "my.com"

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Hostname &lt;String&gt;<p>
Fully-qualified hostname for the appliance

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv4Addr &lt;IPAddress&gt;<p>
"www.xxx.yyy.zzz" (leave blank for DHCP)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv4Gateway &lt;IPAddress&gt;<p>
"www.xxx.yyy.zzz" (leave blank for DHCP)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv4NameServers &lt;Array&gt;<p>
Aliases [-nameServers]
Array of DNS servers: "www.xxx.yyy.zzz", "sss.ttt.uuu.vvv"

<table><tbody><tr><td>Aliases</td><td>nameServers</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv4Subnet &lt;String&gt;<p>
"www.xxx.yyy.zzz" (leave blank for DHCP)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv4Type &lt;String&gt;<p>
"DHCP", "STATIC" or "UNCONFIGURE"

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>STATIC</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv6Addr &lt;IPAddress&gt;<p>
"ssss:tttt:uuuu:vvvv:wwww:xxxx:yyyy:zzzz" (leave blank for DHCP)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv6Gateway &lt;String&gt;<p>
"ssss:tttt:uuuu:vvvv:wwww:xxxx:yyyy:zzzz" (leave blank for DHCP)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv6NameServers &lt;Array&gt;<p>
Array of DNS servers: "fe80::200:f8ff:fe21:67cf", "fe80::200:f8ff:fe21:89cb"

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv6Subnet &lt;String&gt;<p>
"ffff:ffff:ffff:ffff:0:0:0:0" (leave blank for DHCP)

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -IPv6Type &lt;String&gt;<p>
"DHCP", "STATIC" or "UNCONFIGURE"

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>UNCONFIGURE</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -NtpServers &lt;Object&gt;<p>
Deprecated parameter.  NTP Server configuration is now controlled in the Set-HPOVApplianceDateTime Cmdlet.  Please update your scripts accordingly.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -OverrideIPv4DhcpDns &lt;SwitchParameter&gt;<p>
Aliases [-overrideDhcpDns]
Switch to override DHCP provided DNS Servers

<table><tbody><tr><td>Aliases</td><td>overrideDhcpDns</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -OverrideIPv6DhcpDns &lt;SwitchParameter&gt;<p>
Switch to override DHCPv6 provided DNS Servers

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -SearchDomains &lt;Array&gt;<p>
Array of DNS search domains: "my.com", "other.com"

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ServiceIPv4Node1 &lt;IPAddress&gt;<p>
Reserved for Synergy.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ServiceIPv4Node2 &lt;IPAddress&gt;<p>
Reserved for Synergy.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ServiceIPv6Node1 &lt;IPAddress&gt;<p>
Reserved for Synergy.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ServiceIPv6Node2 &lt;IPAddress&gt;<p>
Reserved for Synergy.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -importFile &lt;Object&gt;<p>
Aliases [-i, -import]
 File containing JSON formatted input values for the appliance network configuration parameters.

<table><tbody><tr><td>Aliases</td><td>i, import</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_

 



### Return Values

_**System.Management.Automation.PSCustomObject**_

 

Final Task status (for asynchronous appliance config)



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Set-HPOVApplianceNetworkConfig -hostname "appliance1.my.com" -IPv4Type "DHCP" -IPv6Type "UNCONFIGURE" -domainName "my.com"
</pre>
This example passes in updated values to set for the appliance networking configuration.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
Set-HPOVApplianceNetworkConfig -importFile "c:\myNetworkInput.json"
</pre>
This example passes the name of an input file containing JSON formatted properties and values for the appliance network configuration.



### Related Links

* [Get-HPOVApplianceNetworkConfig](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceNetworkConfig)
* [Get-HPOVApplianceDateTime](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceDateTime)
* [Add-HPOVApplianceTrustedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVApplianceTrustedCertificate)
* [Get-HPOVApplianceTrustedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceTrustedCertificate)
* [Remove-HPOVApplianceTrustedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVApplianceTrustedCertificate)
* [New-HPOVApplianceCsr](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceCsr)
* [Install-HPOVApplianceCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Install-HPOVApplianceCertificate)
* [Set-HPOVApplianceDateTime

https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVApplianceNetworkConfig](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVApplianceDateTime

https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVApplianceNetworkConfig)


***
<div align=right><a href="#Top">Top</a></div>

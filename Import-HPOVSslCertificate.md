<a name="top"></a>
 <h4><a href="#4.10">Library Version 4.10</a></h4>
 <h4><a href="#4.00">Library Version 4.00</a></h4>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <a name="4.10"></a>

### <u>HPE OneView 4.10 Library</u>

## Import-HPOVSslCertificate
<p>
Import an appliance SSL Certificate.

### SYNTAX
<p>
<pre><code>Import-HPOVSslCertificate [-ApplianceConnection] &lt;Array&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
By default, the HPE OneView appliance creates a self-signed SSL Certificate for its WebUI.  There might be a desire to trust the certificate, in case the SHA-1 hash becomes invalid (either due to a certificate change or man-in-the-middle attack) and the caller would like to be notified.  This cmdlet will assist in retrieving and storing the appliance self-generated SSL Certificate into the current users Trusted Root Certification Authorities store.

Please note that the Subject Alternate Name (SAN) must match that of the Appliance hostname you use to connect to your appliance.  If it does not, an SSL conenction failure will ocurr.  When creating a CSR on the appliance, make sure to include the additional FQDN and IP address(es) in the Alternative Name field.


### Parameters

-ApplianceConnection &lt;Array&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td>${Global:ConnectedSessions}</td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**HPOneView.Appliance.Connection**_

 HPE OneView Appliance Connection object



### Return Values

_**None.**_

 





### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
$Connection = Connect-HPOVMgmt Myappliance.domain.com Administrator MyP@ssword
Import-HPOVSslCertificate

</pre>
Import the SSL certificate from the specific appliance.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
Connect-HPOVMgmt Myappliance.domain.com Administrator MyP@ssword
Connect-HPOVMgmt Myappliance2.domain.com Administrator MyP@ssword
$ConnectedSessions | Import-HPOVSslCertificate 

</pre>
Import the SSL Certificate from all connected sessions.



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
* [Set-HPOVApplianceNetworkConfig](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVApplianceNetworkConfig)
* [Set-HPOVSMTPConfig](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSMTPConfig)
* [Set-HPOVSnmpReadCommunity](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSnmpReadCommunity)
* [Stop-HPOVAppliance](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Stop-HPOVAppliance)
* [Remove-HPOVScmbCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVScmbCertificate)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="4.00"></a>

### <u>HPE OneView 4.00 Library</u>

## Import-HPOVSslCertificate
<p>
Import an appliance SSL Certificate.

### SYNTAX
<p>
<pre><code>Import-HPOVSslCertificate [-ApplianceConnection] &lt;Array&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
By default, the HPE OneView appliance creates a self-signed SSL Certificate for its WebUI.  There might be a desire to trust the certificate, in case the SHA-1 hash becomes invalid (either due to a certificate change or man-in-the-middle attack) and the caller would like to be notified.  This cmdlet will assist in retrieving and storing the appliance self-generated SSL Certificate into the current users Trusted Root Certification Authorities store.

Please note that the Subject Alternate Name (SAN) must match that of the Appliance hostname you use to connect to your appliance.  If it does not, an SSL conenction failure will ocurr.  When creating a CSR on the appliance, make sure to include the additional FQDN and IP address(es) in the Alternative Name field.


### Parameters

-ApplianceConnection &lt;Array&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td>${Global:ConnectedSessions}</td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**HPOneView.Appliance.Connection**_

 HPE OneView Appliance Connection object



### Return Values

_**None.**_

 





### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
$Connection = Connect-HPOVMgmt Myappliance.domain.com Administrator MyP@ssword
Import-HPOVSslCertificate

</pre>
Import the SSL certificate from the specific appliance.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
Connect-HPOVMgmt Myappliance.domain.com Administrator MyP@ssword
Connect-HPOVMgmt Myappliance2.domain.com Administrator MyP@ssword
$ConnectedSessions | Import-HPOVSslCertificate 

</pre>
Import the SSL Certificate from all connected sessions.



### Related Links

* [New-HPOVApplianceCsr](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceCsr)
* [Install-HPOVApplianceCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Install-HPOVApplianceCertificate)
* [New-HPOVApplianceSelfSignedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceSelfSignedCertificate)
* [Get-HPOVApplianceCertificateStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceCertificateStatus)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Import-HPOVSslCertificate
<p>
Import an appliance SSL Certificate.

### SYNTAX
<p>
<pre><code>Import-HPOVSslCertificate [-ApplianceConnection] &lt;Array&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
By default, the HPE OneView appliance creates a self-signed SSL Certificate for its WebUI.  There might be a desire to trust the certificate, in case the SHA-1 hash becomes invalid (either due to a certificate change or man-in-the-middle attack) and the caller would like to be notified.  This cmdlet will assist in retrieving and storing the appliance self-generated SSL Certificate into the current users Trusted Root Certification Authorities store.

Please note that the Subject Alternate Name (SAN) must match that of the Appliance hostname you use to connect to your appliance.  If it does not, an SSL conenction failure will ocurr.  When creating a CSR on the appliance, make sure to include the additional FQDN and IP address(es) in the Alternative Name field.


### Parameters

-ApplianceConnection &lt;Array&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td>${Global:ConnectedSessions}</td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**HPOneView.Appliance.Connection**_

 HPE OneView Appliance Connection object



### Return Values

_**None.**_

 





### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
$Connection = Connect-HPOVMgmt Myappliance.domain.com Administrator MyP@ssword
Import-HPOVSslCertificate

</pre>
Import the SSL certificate from the specific appliance.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
Connect-HPOVMgmt Myappliance.domain.com Administrator MyP@ssword
Connect-HPOVMgmt Myappliance2.domain.com Administrator MyP@ssword
$ConnectedSessions | Import-HPOVSslCertificate 

</pre>
Import the SSL Certificate from all connected sessions.



### Related Links

* [New-HPOVApplianceCsr](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceCsr)
* [Install-HPOVApplianceCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Install-HPOVApplianceCertificate)
* [New-HPOVApplianceSelfSignedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceSelfSignedCertificate)
* [Get-HPOVApplianceCertificateStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceCertificateStatus)


***
<div align=right><a href="#Top">Top</a></div>

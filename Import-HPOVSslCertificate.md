<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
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
PS C:\> $Connection = Connect-HPOVMgmt Myappliance.domain.com Administrator MyP@ssword
PS C:\> Import-HPOVSslCertificate

</pre>
Import the SSL certificate from the specific appliance.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Connect-HPOVMgmt Myappliance.domain.com Administrator MyP@ssword
PS C:\> Connect-HPOVMgmt Myappliance2.domain.com Administrator MyP@ssword
PS C:\> $ConnectedSessions | Import-HPOVSslCertificate 

</pre>
Import the SSL Certificate from all connected sessions.



### Related Links

* [New-HPOVApplianceCsr](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceCsr)
* [Install-HPOVApplianceCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Install-HPOVApplianceCertificate)
* [New-HPOVApplianceSelfSignedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceSelfSignedCertificate)
* [Get-HPOVApplianceCertificateStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceCertificateStatus)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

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
PS C:\> $Connection = Connect-HPOVMgmt Myappliance.domain.com Administrator MyP@ssword
PS C:\> Import-HPOVSslCertificate

</pre>
Import the SSL certificate from the specific appliance.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Connect-HPOVMgmt Myappliance.domain.com Administrator MyP@ssword
PS C:\> Connect-HPOVMgmt Myappliance2.domain.com Administrator MyP@ssword
PS C:\> $ConnectedSessions | Import-HPOVSslCertificate 

</pre>
Import the SSL Certificate from all connected sessions.



### Related Links

* [New-HPOVApplianceCsr](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceCsr)
* [Install-HPOVApplianceCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Install-HPOVApplianceCertificate)
* [New-HPOVApplianceSelfSignedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceSelfSignedCertificate)
* [Get-HPOVApplianceCertificateStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceCertificateStatus)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## Import-HPOVSslCertificate
<p>
Import an appliance SSL Certificate.

### SYNTAX
<p>
<pre><code>Import-HPOVSslCertificate [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
By default, the HPE OneView appliance creates a self-signed SSL Certificate for its WebUI.  There might be a desire to trust the certificate, in case the SHA-1 hash becomes invalid (either due to a certificate change or man-in-the-middle attack) and the caller would like to be notified.  This Cmdlet will assist in retrieving and storing the appliance self-generated SSL Certificate into the current users Trusted Root Certification Authorities store.

Please note that the Subject Alternate Name (SAN) must match that of the Appliance hostname you use to connect to your appliance.  If it does not, an SSL conenction failure will ocurr.  When creating a CSR on the appliance, make sure to include the additional FQDN and IP address(es) in the Alternative Name field.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_
 


### Return Values

_**None.**_
 


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> $Connection = Connect-HPOVMgmt Myappliance.domain.com Administrator MyP@ssword
PS C:\> Import-HPOVSslCertificate -ApplianceConnection $Connection

</pre>
Import the SSL certificate from the specific appliance.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Connect-HPOVMgmt Myappliance.domain.com Administrator MyP@ssword
PS C:\> Connect-HPOVMgmt Myappliance2.domain.com Administrator MyP@ssword
PS C:\> Import-HPOVSslCertificate 

</pre>
Import the SSL Certificate from all connected sessions.



### Related Links

* [Show-HPOVSslCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVSslCertificate)
* [New-HPOVApplianceCsr](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceCsr)
* [Install-HPOVApplianceCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Install-HPOVApplianceCertificate)
* [New-HPOVApplianceSelfSignedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceSelfSignedCertificate)
* [Get-HPOVSslCertificateStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSslCertificateStatus)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

## Import-HPOVSslCertificate
<p>
Import an appliance SSL Certificate.

### SYNTAX
<p>
<pre><code>Import-HPOVSslCertificate[ [-Appliance] &lt;Appliance&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
By default, the HP OneView appliance creates a self-signed SSL Certificate for its WebUI.  There might be a desire to trust the certificate, in case the SHA-1 hash becomes invalid (either due to a certificate change or man-in-the-middle attack) and the caller would like to be notified.  This cmdlet will assist in retrieving and storing the appliance self-generated SSL Certificate into the current users Trusted Root Certification Authorities store.

Please note that the Subject Alternate Name (SAN) must match that of the Appliance hostname you use to connect to your appliance.  If it does not, an SSL conenction failure will ocurr.  When creating a CSR on the appliance, make sure to include the additional FQDN and IP address(es) in the Alternative Name field.


### Parameters

-Appliance &lt;Appliance&gt;<p>
Used to specify the applinace to connect to, if an existing connection isn't established from the Connect-HPOVMgmt cmdlet.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td>$script:HPOneViewAppliance</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**None.**_
 


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Import-HPOVSslCertificate -appliance hpov.contoso.com
</pre>
Import the SSL certificate from the specific appliance.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Connect-HPOVMgmt hpov.contoso.com Administrator MyP@ssword
PS C:\> Import-HPOVSslCertificate 

</pre>
Import the SSL Certificate from the existing connection provided by the Connect-HPOVMgmt cmdlet.



### Related Links

* [Show-HPOVSslCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVSslCertificate)
* [New-HPOVApplianceCsr](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceCsr)
* [Install-HPOVApplianceCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Install-HPOVApplianceCertificate)
* [New-HPOVApplianceSelfSignedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceSelfSignedCertificate)
* [Get-HPOVSslCertificateStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSslCertificateStatus)


***
<div align=right><a href="#Top">Top</a></div>

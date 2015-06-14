
<a name="top"></a>

#### <a href="#110">Library Version 1.10</a>
#### <a href="#120">Library Version 1.20</a>

<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Show-HPOVSSLCertificate

#### SYNOPSIS

Display appliance SSL Certificate if untrusted.

#### SYNTAX

<pre><code>Show-HPOVSSLCertificate [[-Appliance] &lt;String&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet displays the HP OneView SSL Certificate if it is untrusted.  Could also be used to verify certificate, as cert object is stored, which is stored in the [bool]PKI.Web.WebSSL.CertificateIsValid property.

#### PARAMETERS

`-Appliance [<String>]`

Used to specify the applinace to connect to, if an existing connection isn't established from the Connect-HPOVMgmt cmdlet. 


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
<td>$script:HPOneViewAppliance </td></tr>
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

_PKI.HPOneView.Certificate_

If Certificate is untrusted, the cert object will be displayed to the user.


#### RELATED LINKS

* [Import-HPOVSslCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/Import-HPOVSslCertificate)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Show-HPOVSslCertificate

</pre>
Show the appliance SSL Certificate status if untrusted.

            
            
***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Show-HPOVSSLCertificate

#### SYNOPSIS

Display appliance SSL Certificate if untrusted.

#### SYNTAX

<pre><code>Show-HPOVSSLCertificate [[-Appliance] &lt;String&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet displays the HP OneView SSL Certificate if it is untrusted.  Could also be used to verify certificate, as cert object is stored, which is stored in the [bool]PKI.Web.WebSSL.CertificateIsValid property.

#### PARAMETERS

`-Appliance [<String>]`

Used to specify the applinace to connect to, if an existing connection isn't established from the Connect-HPOVMgmt cmdlet. 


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
<td>$script:HPOneViewAppliance </td></tr>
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

_PKI.HPOneView.Certificate_

If Certificate is untrusted, the cert object will be displayed to the user.


#### RELATED LINKS

* [Import-HPOVSslCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/Import-HPOVSslCertificate) 
* [New-HPOVApplianceCsr] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVApplianceCsr) 
* [Install-HPOVApplianceCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/Install-HPOVApplianceCertificate) 
* [New-HPOVApplianceSelfSignedCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVApplianceSelfSignedCertificate) 
* [Get-HPOVSslCertificateStatus] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVSslCertificateStatus)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Show-HPOVSslCertificate

</pre>
Show the appliance SSL Certificate status if untrusted.

            
            
***
<div align=right><a href="#Top">Top</a></div>



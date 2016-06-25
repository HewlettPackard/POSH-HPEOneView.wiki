<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVApplianceCertificateStatus

#### SYNOPSIS

Get the appliance SSL certificate status.

#### SYNTAX

<pre><code> Get-HPOVApplianceCertificateStatus [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will retrieve the SSL Certificate details installed on the appliance.  This does not check the validity of the SSL certificate.  Use the Show-HPOVSslCertificate Cmdlet to validate the certificate chain.

#### PARAMETERS


`-ApplianceConnection [<Object>]`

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
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>1</td></tr>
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
_**HPOneView.Appliance.ApplianceSslCertificateStatus [System.Management.Automation.PSCustomObject]**_
 <p> Formatted table display of the SSL Certificate object.
 <p>
#### RELATED LINKS

* [New-HPOVApplianceCsr] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceCsr) 
* [Install-HPOVApplianceCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Install-HPOVApplianceCertificate) 
* [New-HPOVApplianceSelfSignedCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceSelfSignedCertificate) 
* [Show-HPOVSslCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVSslCertificate) 
* [Import-HPOVSslCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Import-HPOVSslCertificate)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVApplianceCertificateStatus

</pre>


            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVApplianceCertificateStatus

#### SYNOPSIS

Get the appliance SSL certificate status.

#### SYNTAX

<pre><code> Get-HPOVApplianceCertificateStatus  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This CMDLET will retrieve the SSL Certificate details installed on the appliance.  This does not check the validity of the SSL certificate.  Use the Show-HPOVSslCertificate CMDLET to validate the certificate chain.

#### PARAMETERS


`- <>`

	 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td></td></tr>
<tr>
<td>Position?</td>
<td></td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td></td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td></td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**HPOneView.Appliance.ApplianceSslCertificateStatus [System.Management.Automation.PSCustomObject]**_
 <p> Formatted table display of the SSL Certificate object.
 <p>
#### RELATED LINKS

* [New-HPOVApplianceCsr] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceCsr) 
* [Install-HPOVApplianceCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Install-HPOVApplianceCertificate) 
* [New-HPOVApplianceSelfSignedCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceSelfSignedCertificate) 
* [Show-HPOVSslCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVSslCertificate) 
* [Import-HPOVSslCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Import-HPOVSslCertificate)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVApplianceCertificateStatus

</pre>


            
            

***
<div align=right><a href="#Top">Top</a></div>



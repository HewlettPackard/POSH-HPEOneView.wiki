<a name="top"></a>

#### <a href="#120">Library Version 1.20</a>
            
<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Install-HPOVApplianceCertificate

#### SYNOPSIS

Install signed private key.

#### SYNTAX

<pre><code>Install-HPOVApplianceCertificate [-Certificate] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

After using New-HPOVApplianceCSR to generate a Certificate Signing Request (CSR), this CMDLET will install the CA signed and approved SSL private key to the appliance.

#### PARAMETERS

`-Certificate <Object>`

Aliases [-PrivateKey] 

 The private key certificate for the appliance. Use Get-Content (GC) to read the source CER file and pass to the cmdlet via pipeline or this parameter. 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_System.String_

    Certificate file read by Get-Content -Raw. 
_System.Array_

    Certificate file read by Get-Content.

#### OUTPUTS

_HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]_

Async task resource object to monitor committing certificate, and deploying HP SIM SSO certificate update to managed/monitored devices.


#### RELATED LINKS

* [New-HPOVApplianceCsr] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVApplianceCsr) 
* [New-HPOVApplianceSelfSignedCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVApplianceSelfSignedCertificate) 
* [Get-HPOVSslCertificateStatus] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVSslCertificateStatus) 
* [Show-HPOVSslCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/Show-HPOVSslCertificate) 
* [Import-HPOVSslCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/Import-HPOVSslCertificate)

#### EXAMPLES
        
<pre>
        
 

</pre>


            
            
***
<div align=right><a href="#Top">Top</a></div>



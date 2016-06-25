<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Install-HPOVApplianceCertificate

#### SYNOPSIS

Install signed private key.

#### SYNTAX

<pre><code> Install-HPOVApplianceCertificate [-Certificate] &lt;Object&gt; [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

After using New-HPOVApplianceCSR to generate a Certificate Signing Request (CSR), this Cmdlet will install the CA signed and approved SSL private key to the appliance.

#### PARAMETERS


`-Certificate <Object>`

	Aliases [-PrivateKey] 

 The private key certificate for the appliance. Use Get-Content (GC) to read the source CER file and pass to the Cmdlet via pipeline or this parameter. 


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
_**System.String**_
 <p> Certificate file read by Get-Content -Raw.
 <p> _**System.Array**_
 <p> Certificate file read by Get-Content.
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async task resource object to monitor committing certificate, and deploying HP SIM SSO certificate update to managed/monitored devices.
 
 #.EXAMPLE
 PS C:\> $Task = gc C:\dir\hpov.cer | Install-HPOVApplianceCertificate | Wait-HPOVTaskComplete
 
 Read the signed SSL certificate private key and install it on the appliance, and wait for the task to complete.
 
 #.EXAMPLE
 PS C:\> $cert = GC C:\dir\hpov.cer
 PS C:\> Install-HPOVApplianceCertificate $Cert | Wait-HPOVTaskComplete
 
 Read the signed SSL certificate private key and install it on the appliance, and wait for the task to complete.
 <p>
#### RELATED LINKS

* [New-HPOVApplianceCsr] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceCsr) 
* [New-HPOVApplianceSelfSignedCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceSelfSignedCertificate) 
* [Get-HPOVSslCertificateStatus] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSslCertificateStatus) 
* [Show-HPOVSslCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVSslCertificate) 
* [Import-HPOVSslCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Import-HPOVSslCertificate)


#### EXAMPLES
        
<pre>
        
 

</pre>


            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Install-HPOVApplianceCertificate

#### SYNOPSIS

Install signed private key.

#### SYNTAX

<pre><code> Install-HPOVApplianceCertificate [-Certificate] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre>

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
_**System.String**_
 <p> Certificate file read by Get-Content -Raw.
 <p> _**System.Array**_
 <p> Certificate file read by Get-Content.
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async task resource object to monitor committing certificate, and deploying HP SIM SSO certificate update to managed/monitored devices.
 
 #.EXAMPLE
 PS C:\> $Task = gc C:\dir\hpov.cer | Install-HPOVApplianceCertificate | Wait-HPOVTaskComplete
 
 Read the signed SSL certificate private key and install it on the appliance, and wait for the task to complete.
 
 #.EXAMPLE
 PS C:\> $cert = GC C:\dir\hpov.cer
 PS C:\> Install-HPOVApplianceCertificate $Cert | Wait-HPOVTaskComplete
 
 Read the signed SSL certificate private key and install it on the appliance, and wait for the task to complete.
 <p>
#### RELATED LINKS

* [New-HPOVApplianceCsr] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceCsr) 
* [New-HPOVApplianceSelfSignedCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceSelfSignedCertificate) 
* [Get-HPOVSslCertificateStatus] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSslCertificateStatus) 
* [Show-HPOVSslCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVSslCertificate) 
* [Import-HPOVSslCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Import-HPOVSslCertificate)


#### EXAMPLES
        
<pre>
        
 

</pre>


            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Install-HPOVApplianceCertificate
<p>
Install signed private key.

### SYNTAX
<p>
<pre><code>Install-HPOVApplianceCertificate [-Path] &lt;Object&gt;[ [-Async] &lt;SwitchParameter&gt;][ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
After using New-HPOVApplianceCSR to generate a Certificate Signing Request (CSR), this CMDLET will install the CA signed and approved SSL private key to the appliance.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify the HPOneView.Appliance.Connection object or Name property value.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Async &lt;SwitchParameter&gt;<p>
Use this parameter to immediately return the async task.  By default, the Cmdlet will wait for the task to complete.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Path &lt;Object&gt;<p>
Aliases [-PrivateKey, -Certificate]
The private key certificate for the appliance. Use Get-Content (GC) to read the source CER file and pass to the cmdlet via pipeline or this parameter.

<table><tbody><tr><td>Aliases</td><td>PrivateKey, Certificate</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.String**_

 Certificate file read by Get-Content -Raw

 _**System.IO.FileInfo**_

 Certificate file path

 _**System.Collections.ArrayList**_

 Certificate file read by Get-Content



### Return Values

_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_

 

Async task resource object to monitor committing certificate, and deploying HPE SSO certificate update to managed/monitored devices



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
$Task = gc C:\dir\hpov.cer | Install-HPOVApplianceCertificate

</pre>
Read the signed SSL certificate private key and install it on the appliance, and wait for the task to complete.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
$cert = GC C:\dir\hpov.cer
$TaskToMonitor = Install-HPOVApplianceCertificate -Path $Cert -Async
C:\> $TaskToMonitor | Wait-HPOVTaskComplete
</pre>
Read the signed SSL certificate private key and install it on the appliance, and wait for the task to complete.



### Related Links

* [New-HPOVApplianceCsr](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceCsr)
* [New-HPOVApplianceSelfSignedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceSelfSignedCertificate)
* [Get-HPOVApplianceCertificateStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceCertificateStatus)
* [Import-HPOVSslCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Import-HPOVSslCertificate)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## Install-HPOVApplianceCertificate
<p>
Install signed private key.

### SYNTAX
<p>
<pre><code>Install-HPOVApplianceCertificate [-Path] &lt;&gt; [-Async] &lt;&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
After using New-HPOVApplianceCSR to generate a Certificate Signing Request (CSR), this CMDLET will install the CA signed and approved SSL private key to the appliance.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify the HPOneView.Appliance.Connection object or Name property value.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Async &lt;&gt;<p>


<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td></td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Path &lt;&gt;<p>


<table><tbody><tr><td>Aliases</td><td>PrivateKey, Certificate</td></tr><tr><td>Required?</td><td></td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.String**_

 Certificate file read by Get-Content -Raw

 _**System.Collections.ArrayList **_

 Certificate file read by Get-Content



### Return Values

_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_

 

Async task resource object to monitor committing certificate, and deploying HP SIM SSO certificate update to managed/monitored devices 
 #.EXAMPLE
 PS C:\> $Task = gc C:\dir\hpov.cer | Install-HPOVApplianceCertificate | Wait-HPOVTaskComplete
 
 Read the signed SSL certificate private key and install it on the appliance, and wait for the task to complete 
 #.EXAMPLE
 PS C:\> $cert = GC C:\dir\hpov.cer
 PS C:\> Install-HPOVApplianceCertificate $Cert | Wait-HPOVTaskComplete
 
 Read the signed SSL certificate private key and install it on the appliance, and wait for the task to complete



### Examples


### Related Links

* [New-HPOVApplianceCsr](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceCsr)
* [New-HPOVApplianceSelfSignedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceSelfSignedCertificate)
* [Get-HPOVApplianceCertificateStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceCertificateStatus)
* [Import-HPOVSslCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Import-HPOVSslCertificate)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## Install-HPOVApplianceCertificate
<p>
Install signed private key.

### SYNTAX
<p>
<pre><code>Install-HPOVApplianceCertificate [-Certificate] &lt;Object&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
After using New-HPOVApplianceCSR to generate a Certificate Signing Request (CSR), this Cmdlet will install the CA signed and approved SSL private key to the appliance.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value.

Default Value: ${Global:ConnectSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Certificate &lt;Object&gt;<p>
Aliases [-PrivateKey]
The private key certificate for the appliance. Use Get-Content (GC) to read the source CER file and pass to the Cmdlet via pipeline or this parameter.

<table><tbody><tr><td>Aliases</td><td>PrivateKey</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.String**_

 Certificate file read by Get-Content -Raw.


 _**System.Array**_

 Certificate file read by Get-Content.




### Return Values

_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_

 

Async task resource object to monitor committing certificate, and deploying HP SIM SSO certificate update to managed/monitored devices.
 
 #.EXAMPLE
 PS C:\> $Task = gc C:\dir\hpov.cer | Install-HPOVApplianceCertificate | Wait-HPOVTaskComplete
 
 Read the signed SSL certificate private key and install it on the appliance, and wait for the task to complete.
 
 #.EXAMPLE
 PS C:\> $cert = GC C:\dir\hpov.cer
 PS C:\> Install-HPOVApplianceCertificate $Cert | Wait-HPOVTaskComplete
 
 Read the signed SSL certificate private key and install it on the appliance, and wait for the task to complete.




### Examples


### Related Links

* [New-HPOVApplianceCsr](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceCsr)
* [New-HPOVApplianceSelfSignedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceSelfSignedCertificate)
* [Get-HPOVSslCertificateStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSslCertificateStatus)
* [Show-HPOVSslCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVSslCertificate)
* [Import-HPOVSslCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Import-HPOVSslCertificate)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

## Install-HPOVApplianceCertificate
<p>
Install signed private key.

### SYNTAX
<p>
<pre><code>Install-HPOVApplianceCertificate [-Certificate] &lt;Certificate&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
After using New-HPOVApplianceCSR to generate a Certificate Signing Request (CSR), this CMDLET will install the CA signed and approved SSL private key to the appliance.


### Parameters

-Certificate &lt;Certificate&gt;<p>
Aliases [-PrivateKey]
The private key certificate for the appliance. Use Get-Content (GC) to read the source CER file and pass to the cmdlet via pipeline or this parameter.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.String**_
 Certificate file read by Get-Content -Raw.
 _**System.Array**_
 Certificate file read by Get-Content.


### Return Values

_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 
Async task resource object to monitor committing certificate, and deploying HP SIM SSO certificate update to managed/monitored devices.
 
 #.EXAMPLE
 PS C:\> $Task = gc C:\dir\hpov.cer | Install-HPOVApplianceCertificate | Wait-HPOVTaskComplete
 
 Read the signed SSL certificate private key and install it on the appliance, and wait for the task to complete.
 
 #.EXAMPLE
 PS C:\> $cert = GC C:\dir\hpov.cer
 PS C:\> Install-HPOVApplianceCertificate $Cert | Wait-HPOVTaskComplete
 
 Read the signed SSL certificate private key and install it on the appliance, and wait for the task to complete.



### Examples


### Related Links

* [New-HPOVApplianceCsr](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceCsr)
* [New-HPOVApplianceSelfSignedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceSelfSignedCertificate)
* [Get-HPOVSslCertificateStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSslCertificateStatus)
* [Show-HPOVSslCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVSslCertificate)
* [Import-HPOVSslCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Import-HPOVSslCertificate)


***
<div align=right><a href="#Top">Top</a></div>

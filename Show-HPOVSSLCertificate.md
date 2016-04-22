<a name="top"></a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Show-HPOVSSLCertificate

#### SYNOPSIS

Display appliance SSL Certificate if untrusted.

#### SYNTAX

<pre><code> Show-HPOVSSLCertificate [[-Appliance] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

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
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**PKI.HPOneView.Certificate**_
 <p> If Certificate is untrusted, the cert object will be displayed to the user.
 <p>
#### RELATED LINKS

* [Import-HPOVSslCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Import-HPOVSslCertificate) 
* [New-HPOVApplianceCsr] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceCsr) 
* [Install-HPOVApplianceCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Install-HPOVApplianceCertificate) 
* [New-HPOVApplianceSelfSignedCertificate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceSelfSignedCertificate) 
* [Get-HPOVSslCertificateStatus] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSslCertificateStatus)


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

Wait-HPOVTaskStart

#### SYNOPSIS

Wait for a task to start.

#### SYNTAX

<pre><code> Wait-HPOVTaskStart [-task] &lt;Object&gt; [[-timeout] &lt;TimeSpan&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Wait for the given task to "start" (get beyond validation phase) or timeout

#### PARAMETERS


`-task <Object>`

	Aliases [-taskuri] 

 The uri or object of the task resource to wait for. 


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


`-timeout [<TimeSpan>]`

	The time or object to wait for the task to start.  Default is to wait for 20 minutes. 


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
<td>$script:defaultTimeout </td></tr>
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
 <p> Task completion or error message.
 <p>
#### RELATED LINKS

* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete) 
* [Get-HPOVTask] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVTask)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Wait-HPOVTaskstart /rest/tasks/F08EE040-DBA7-4806-BB62-993DD0CB4250

</pre>
Wait for task to start

            
            

***
<div align=right><a href="#Top">Top</a></div>



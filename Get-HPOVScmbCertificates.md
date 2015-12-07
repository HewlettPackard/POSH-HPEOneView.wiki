<a name="top"></a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVScmbCertificates

#### SYNOPSIS

Get State Change Message Bus certificates.

#### SYNTAX

<pre><code>Get-HPOVScmbCertificates  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code>Get-HPOVScmbCertificates  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Retrieve and store the certificates necessary to register with the State Change Message Bus.  The SCMB only supports a single read-only "account".

#### PARAMETERS


`-Location <String>`

	Aliases [-Save] 

 Directory to store the SSL certificates.  If the directory doesn't exist, it will be created. 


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


`-ConvertToPFx [<SwitchParameter>]`

	Aliases [-pfx]		 

 Convert rabbitmq_readonly client certificate to PFX format for .Net consumption. 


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


`-Password <SecureString>`

	Password that will be used to encrypt the PFX client certificate. 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_SecureString_

    Password for PFX file

#### OUTPUTS

_3 files will be created:      • ca.pem - Appliance Root Certificate Authority     • cert.pem - Appliance managed rabbitmq_readonly user Public Key     • privateKey.pem - Appliance managed rabbitmq_readonly user Client Certificate_

#### RELATED LINKS



#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $directory = 'C:\scmbcerts'
PS C:\> Get-HPOVScmbCertificates $directory


</pre>
Get the HP OneView appliance SCMB SSL certificates, and save them in C:\scmbcerts.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> read-host -AsSecureString | Get-HPOVScmbCertificates C:\scmbcerts -pfx

</pre>
Prompt for secure password input and pipe the value to Get-HPOVScmbCertificates to convert the cert.pem to PFX format with the pipeline secure password.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Wait-HPOVTaskStart

#### SYNOPSIS

Wait for a task to start.

#### SYNTAX

<pre><code>Wait-HPOVTaskStart  [&lt;CommonParameters&gt;]</code></pre>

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

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

Task completion or error message.


#### RELATED LINKS

* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/Wait-HPOVTaskComplete) 
* [Get-HPOVTask] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVTask)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Wait-HPOVTaskstart /rest/tasks/F08EE040-DBA7-4806-BB62-993DD0CB4250

</pre>
Wait for task to start

            
            

***
<div align=right><a href="#Top">Top</a></div>



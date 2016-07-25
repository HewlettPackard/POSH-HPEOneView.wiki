<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
<a name="2.00"></a>
### <u>HPE OneView 2.00 Library</u>
<p>
## Get-HPOVScmbCertificates
<p>
Get State Change Message Bus certificates.
### SYNTAX
<p>
<pre><code>Get-HPOVScmbCertificates [-Location] &lt;String&gt; [-Password] &lt;SecureString&gt;[ [-ConvertToPFx] &lt;SwitchParameter&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Get-HPOVScmbCertificates [-Location] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
Retrieve and store the certificates necessary to register with the State Change Message Bus.  The SCMB only supports a single read-only "account".

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ConvertToPFx &lt;SwitchParameter&gt;<p>
Aliases [-pfx]		
Convert rabbitmq_readonly client certificate to PFX format for .Net consumption.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Location &lt;String&gt;<p>
Aliases [-Save]
Directory to store the SSL certificates.  If the directory doesn't exist, it will be created.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td>($pwd).path</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Password &lt;SecureString&gt;<p>
Password that will be used to encrypt the PFX client certificate.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**SecureString**_
<p> Password for PFX file
<p>### Return Values

_**3 files will be created:**_
<p> 
     * {ApplianceConnection_Name}_ca.cer - Appliance internal Root Certificate Authority
     * {ApplianceConnection_Name}_cert.cer - Appliance managed rabbitmq_readonly user Public Key
     * {ApplianceConnection_Name}_privateKey.key - Appliance managed rabbitmq_readonly user Client Certificate
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVScmbCertificates
</pre><p>
Get the HPE OneView appliance SCMB SSL certificates, and save them in the current directory.

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> read-host 'Password' -AsSecureString | Get-HPOVScmbCertificates C:\scmbcerts -pfx
</pre><p>
Prompt for secure password input and pipe the value to Get-HPOVScmbCertificates to convert the cert.pem to PFX format with the pipeline secure password.

### Related Links


<div align=right><a href="#Top">Top</a></div>

<a name="1.20"></a>
### <u>HPE OneView 1.20 Library</u>
<p>
## Get-HPOVScmbCertificates
<p>
Get State Change Message Bus certificates.
### SYNTAX
<p>
<pre><code>Get-HPOVScmbCertificates [-Location] &lt;Location&gt;[ [-ConvertToPFx] &lt;ConvertToPFx&gt;] [-Password] &lt;Password&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Get-HPOVScmbCertificates [-Location] &lt;Location&gt; [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
Retrieve and store the certificates necessary to register with the State Change Message Bus.  The SCMB only supports a single read-only "account".

### Parameters

-Location &lt;Location&gt;<p>
Aliases [-Save]
Directory to store the SSL certificates.  If the directory doesn't exist, it will be created.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -ConvertToPFx &lt;ConvertToPFx&gt;<p>
Aliases [-pfx]		
Convert rabbitmq_readonly client certificate to PFX format for .Net consumption.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -Password &lt;Password&gt;<p>
Password that will be used to encrypt the PFX client certificate.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**SecureString**_
<p> Password for PFX file<p>### Return Values

_**3 files will be created:**_
<p> 
     • ca.pem - Appliance Root Certificate Authority
     • cert.pem - Appliance managed rabbitmq_readonly user Public Key
     • privateKey.pem - Appliance managed rabbitmq_readonly user Client Certificate
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> $directory = 'C:\scmbcerts'
PS C:\> Get-HPOVScmbCertificates $directory

</pre><p>
Get the HP OneView appliance SCMB SSL certificates, and save them in C:\scmbcerts.

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> read-host -AsSecureString | Get-HPOVScmbCertificates C:\scmbcerts -pfx
</pre><p>
Prompt for secure password input and pipe the value to Get-HPOVScmbCertificates to convert the cert.pem to PFX format with the pipeline secure password.

### Related Links


<div align=right><a href="#Top">Top</a></div>


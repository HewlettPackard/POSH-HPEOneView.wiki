<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVScmbCertificates

#### SYNOPSIS

Get State Change Message Bus certificates.

#### SYNTAX

<pre><code> Get-HPOVScmbCertificates [[-Location] &lt;String&gt;] [[-ConvertToPFx] &lt;SwitchParameter&gt;] [-Password] &lt;SecureString&gt; [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVScmbCertificates [[-Location] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Retrieve and store the certificates necessary to register with the State Change Message Bus.  The SCMB only supports a single read-only "account".

#### PARAMETERS


`-Location [<String>]`

	Aliases [-Save] 

 Directory to store the SSL certificates.  If the directory doesn't exist, it will be created. 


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
<td>($pwd).path </td></tr>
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


`-ApplianceConnection [<Object>]`

	Aliases [-Appliance] 

  
 Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). 
  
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
_**SecureString**_
 <p> Password for PFX file
 <p>

#### OUTPUTS
_**3 files will be created:**_
 <p> 
     * {ApplianceConnection_Name}_ca.cer - Appliance internal Root Certificate Authority
     * {ApplianceConnection_Name}_cert.cer - Appliance managed rabbitmq_readonly user Public Key
     * {ApplianceConnection_Name}_privateKey.key - Appliance managed rabbitmq_readonly user Client Certificate
 <p>
#### RELATED LINKS



#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVScmbCertificates

</pre>
Get the HPE OneView appliance SCMB SSL certificates, and save them in the current directory.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> read-host 'Password' -AsSecureString | Get-HPOVScmbCertificates C:\scmbcerts -pfx

</pre>
Prompt for secure password input and pipe the value to Get-HPOVScmbCertificates to convert the cert.pem to PFX format with the pipeline secure password.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVScmbCertificates

#### SYNOPSIS

Get State Change Message Bus certificates.

#### SYNTAX

<pre><code> Get-HPOVScmbCertificates [-Location] &lt;String&gt; [[-ConvertToPFx] &lt;SwitchParameter&gt;] [-Password] &lt;SecureString&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVScmbCertificates [-Location] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre>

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
_**SecureString**_
 <p> Password for PFX file
 <p>

#### OUTPUTS
_**3 files will be created:**_
 <p> 
     • ca.pem - Appliance Root Certificate Authority
     • cert.pem - Appliance managed rabbitmq_readonly user Public Key
     • privateKey.pem - Appliance managed rabbitmq_readonly user Client Certificate
 <p>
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



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVScmbCertificates

#### SYNOPSIS

Get State Change Message Bus certificates.

#### SYNTAX

<pre><code> Get-HPOVScmbCertificates [-Location] &lt;String&gt; [[-ConvertToPFx] &lt;SwitchParameter&gt;] [-Password] &lt;SecureString&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVScmbCertificates [-Location] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre>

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
_**SecureString**_
 <p> Password for PFX file
 <p>

#### OUTPUTS
_**3 files will be created:**_
 <p> 
 • ca.pem - Appliance Root Certificate Authority
 • cert.pem - Appliance managed rabbitmq_readonly user Public Key
 • privateKey.pem - Appliance managed rabbitmq_readonly user Client Certificate
 <p>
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



<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## New-HPOVApplianceCsr
<p>
Generate appliance CSR

### SYNTAX
<p>
<pre><code>New-HPOVApplianceCsr [-Country] &lt;String&gt; [-State] &lt;String&gt; [-Organization] &lt;String&gt; [-CommonName] &lt;String&gt; [-City] &lt;String&gt; [-OrganizationalUnit] &lt;String&gt; [-AlternativeName] &lt;String&gt; [-ContactName] &lt;String&gt; [-Email] &lt;String&gt; [-Surname] &lt;String&gt; [-GivenName] &lt;String&gt; [-Initials] &lt;String&gt; [-DNQualifier] &lt;String&gt; [-ChallengePassword] &lt;String&gt; [-UnstructuredName] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This cmdlet will create the CSR for an given appliance, to then be submitted to a CA.


### Parameters

-AlternativeName &lt;String&gt;<p>
Aliases [-SAN]
An optional entry containing additional names that apply to the owner of the certificate, possibly including additional e-mail addresses, DNS names, IP addresses and other identifiers. 

Example: "hpov.example.com,hpov,192.168.1.1"

<table><tbody><tr><td>Aliases</td><td>SAN</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ChallengePassword &lt;String&gt;<p>
The challenge password is a required entry and must contain a minimum of 8 characters.  If you wish to be prompted to supply the password, use an asterisk (*) character.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -City &lt;String&gt;<p>
Aliases [-L, -Locality]
The city or locality is a required entry, can contain up to 128 characters.

<table><tbody><tr><td>Aliases</td><td>L, Locality</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -CommonName &lt;String&gt;<p>
Aliases [-CN]
The common name is a required entry, and can be FQDN/hostname or IPv4/IPv6 address. 

Example: "hpov.example.com"

<table><tbody><tr><td>Aliases</td><td>CN</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ContactName &lt;String&gt;<p>
Aliases [-Contact]
The name of the contact person, may not exceed 64 characters.

<table><tbody><tr><td>Aliases</td><td>Contact</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Country &lt;String&gt;<p>
Aliases [-C]
The country code in either Full English or ISO3166-2 two-character format, is a required entry and must contain only two letters.

<table><tbody><tr><td>Aliases</td><td>C</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -DNQualifier &lt;String&gt;<p>
The distinguished name qualifier, which further identifies the certificate recipient, which may not exceed 128 characters.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Email &lt;String&gt;<p>
The contact person's email address, which may not exceed 128 characters and is of the format name@domain.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -GivenName &lt;String&gt;<p>
Aliases [-Giv]
The contact person's first name, which may not exceed 64 characters.

<table><tbody><tr><td>Aliases</td><td>Giv</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Initials &lt;String&gt;<p>
The contact person's initials, which may not exceed 20 characters.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Organization &lt;String&gt;<p>
Aliases [-O]
The organization name is a required entry, can contain up to 64 characters.

<table><tbody><tr><td>Aliases</td><td>O</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -OrganizationalUnit &lt;String&gt;<p>
Aliases [-OU]
The entry for the organizational unit name, may not exceed 64 characters.

<table><tbody><tr><td>Aliases</td><td>OU</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -State &lt;String&gt;<p>
Aliases [-ST, -Province]
The state or province is a required entry, can contain up to 128 characters.

<table><tbody><tr><td>Aliases</td><td>ST, Province</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Surname &lt;String&gt;<p>
Aliases [-Sur]
The contact person's family name, which may not exceed 64 characters.

<table><tbody><tr><td>Aliases</td><td>Sur</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -UnstructuredName &lt;String&gt;<p>
Aliases [-UN]
Defined by the certificate authority, and may contain up to 64 characters.  Consult the certificate authority's administrator or documentation for more information.

<table><tbody><tr><td>Aliases</td><td>UN</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**System.Management.Automation.PSCustomObject**_
 
Object that contains the base64data property, which can then be written to a file or submitted to CA


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> $CSR = @{
>> 	Country = "US";
>>  State = "California";
>>  City = "Palo Alto";
>>  Organization = "Hewlett-Packard";
>>  CommonName = "hpov.example.com";
>>  AlternativeName = "hpov.example.com,192.168.1.1,hpov"
>> }
>>
PS C:\> $request = New-HPOVApplianceCsr @CSR -ApplianceConnection Appliance.domain.com
PS C:\> Set-Content -path C:\dir\hpov.csr -value $request.base64Data -Force

</pre>
Create a CSR request to submit to CA.



### Related Links

* [Install-HPOVApplianceCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Install-HPOVApplianceCertificate)
* [New-HPOVApplianceSelfSignedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceSelfSignedCertificate)
* [Get-HPOVApplianceCertificateStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceCertificateStatus)
* [Import-HPOVSslCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Import-HPOVSslCertificate)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## New-HPOVApplianceCsr
<p>
Generate appliance CSR

### SYNTAX
<p>
<pre><code>New-HPOVApplianceCsr [-Country] &lt;String&gt; [-State] &lt;String&gt; [-Organization] &lt;String&gt; [-CommonName] &lt;String&gt; [-City] &lt;String&gt; [-OrganizationalUnit] &lt;String&gt; [-AlternativeName] &lt;String&gt; [-ContactName] &lt;String&gt; [-Email] &lt;String&gt; [-Surname] &lt;String&gt; [-GivenName] &lt;String&gt; [-Initials] &lt;String&gt; [-DNQualifier] &lt;String&gt; [-ChallengePassword] &lt;String&gt; [-UnstructuredName] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This cmdlet will create the CSR for an given appliance, to then be submitted to a CA.


### Parameters

-AlternativeName &lt;String&gt;<p>
Aliases [-SAN]
An optional entry containing additional names that apply to the owner of the certificate, possibly including additional e-mail addresses, DNS names, IP addresses and other identifiers. 

Example: "hpov.example.com,hpov,192.168.1.1"

<table><tbody><tr><td>Aliases</td><td>SAN</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ChallengePassword &lt;String&gt;<p>
The challenge password is a required entry and must contain a minimum of 8 characters.  If you wish to be prompted to supply the password, use an asterisk (*) character.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -City &lt;String&gt;<p>
Aliases [-L, -Locality]
The city or locality is a required entry, can contain up to 128 characters.

<table><tbody><tr><td>Aliases</td><td>L, Locality</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -CommonName &lt;String&gt;<p>
Aliases [-CN]
The common name is a required entry, and can be FQDN/hostname or IPv4/IPv6 address. 

Example: "hpov.example.com"

<table><tbody><tr><td>Aliases</td><td>CN</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ContactName &lt;String&gt;<p>
Aliases [-Contact]
The name of the contact person, may not exceed 64 characters.

<table><tbody><tr><td>Aliases</td><td>Contact</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Country &lt;String&gt;<p>
Aliases [-C]
The country code in either Full English or ISO3166-2 two-character format, is a required entry and must contain only two letters.

<table><tbody><tr><td>Aliases</td><td>C</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -DNQualifier &lt;String&gt;<p>
The distinguished name qualifier, which further identifies the certificate recipient, which may not exceed 128 characters.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Email &lt;String&gt;<p>
The contact person's email address, which may not exceed 128 characters and is of the format name@domain.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -GivenName &lt;String&gt;<p>
Aliases [-Giv]
The contact person's first name, which may not exceed 64 characters.

<table><tbody><tr><td>Aliases</td><td>Giv</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Initials &lt;String&gt;<p>
The contact person's initials, which may not exceed 20 characters.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Organization &lt;String&gt;<p>
Aliases [-O]
The organization name is a required entry, can contain up to 64 characters.

<table><tbody><tr><td>Aliases</td><td>O</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -OrganizationalUnit &lt;String&gt;<p>
Aliases [-OU]
The entry for the organizational unit name, may not exceed 64 characters.

<table><tbody><tr><td>Aliases</td><td>OU</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -State &lt;String&gt;<p>
Aliases [-ST, -Province]
The state or province is a required entry, can contain up to 128 characters.

<table><tbody><tr><td>Aliases</td><td>ST, Province</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Surname &lt;String&gt;<p>
Aliases [-Sur]
The contact person's family name, which may not exceed 64 characters.

<table><tbody><tr><td>Aliases</td><td>Sur</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -UnstructuredName &lt;String&gt;<p>
Aliases [-UN]
Defined by the certificate authority, and may contain up to 64 characters.  Consult the certificate authority's administrator or documentation for more information.

<table><tbody><tr><td>Aliases</td><td>UN</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**System.Management.Automation.PSCustomObject**_
 
Object that contains the base64data property, which can then be written to a file or submitted to CA


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> $CSR = @{
>> 	Country = "US";
>>  State = "California";
>>  City = "Palo Alto";
>>  Organization = "Hewlett-Packard";
>>  CommonName = "hpov.example.com";
>>  AlternativeName = "hpov.example.com,192.168.1.1,hpov"
>> }
>>
PS C:\> $request = New-HPOVApplianceCsr @CSR -ApplianceConnection Appliance.domain.com
PS C:\> Set-Content -path C:\dir\hpov.csr -value $request.base64Data -Force

</pre>
Create a CSR request to submit to CA.



### Related Links

* [Install-HPOVApplianceCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Install-HPOVApplianceCertificate)
* [New-HPOVApplianceSelfSignedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceSelfSignedCertificate)
* [Get-HPOVApplianceCertificateStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVApplianceCertificateStatus)
* [Import-HPOVSslCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Import-HPOVSslCertificate)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## New-HPOVApplianceCsr
<p>
Generate appliance CSR

### SYNTAX
<p>
<pre><code>New-HPOVApplianceCsr [-Country] &lt;String&gt; [-State] &lt;String&gt; [-City] &lt;String&gt; [-Organization] &lt;String&gt; [-CommonName] &lt;String&gt; [-OrganizationalUnit] &lt;String&gt; [-AlternativeName] &lt;String&gt; [-ContactName] &lt;String&gt; [-Email] &lt;String&gt; [-Surname] &lt;String&gt; [-GivenName] &lt;String&gt; [-Initials] &lt;String&gt; [-DNQualifier] &lt;String&gt; [-ChallengePassword] &lt;String&gt; [-UnstructuredName] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This Cmdlet will create the CSR for an given appliance, to then be submitted to a CA.


### Parameters

-AlternativeName &lt;String&gt;<p>
Aliases [-SAN]
An optional entry containing additional names that apply to the owner of the certificate, possibly including additional e-mail addresses, DNS names, IP addresses and other identifiers. 

Example: "hpov.example.com,hpov,192.168.1.1"

<table><tbody><tr><td>Aliases</td><td>SAN</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>6</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value.

Default Value: ${Global:ConnectSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ChallengePassword &lt;String&gt;<p>
The challenge password is a required entry and must contain a minimum of 8 characters.  If you wish to be prompted to supply the password, use an asterisk (*) character.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>13</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -City &lt;String&gt;<p>
Aliases [-L, -Locality]
The city or locality is a required entry, can contain up to 128 characters.

<table><tbody><tr><td>Aliases</td><td>L, Locality</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -CommonName &lt;String&gt;<p>
Aliases [-CN]
The common name is a required entry, and can be FQDN/hostname or IPv4/IPv6 address. 

Example: "hpov.example.com"

<table><tbody><tr><td>Aliases</td><td>CN</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>4</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ContactName &lt;String&gt;<p>
Aliases [-Contact]
The name of the contact person, may not exceed 64 characters.

<table><tbody><tr><td>Aliases</td><td>Contact</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>7</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Country &lt;String&gt;<p>
Aliases [-C]
The country code is a required entry and must contain only two letters.

<table><tbody><tr><td>Aliases</td><td>C</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -DNQualifier &lt;String&gt;<p>
The distinguished name qualifier, which further identifies the certificate recipient, which may not exceed 128 characters.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>12</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Email &lt;String&gt;<p>
The contact person's email address, which may not exceed 128 characters and is of the format name@domain.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>8</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -GivenName &lt;String&gt;<p>
Aliases [-Giv]
The contact person's first name, which may not exceed 64 characters.

<table><tbody><tr><td>Aliases</td><td>Giv</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>10</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Initials &lt;String&gt;<p>
The contact person's initials, which may not exceed 20 characters.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>11</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Organization &lt;String&gt;<p>
Aliases [-O]
The organization name is a required entry, can contain up to 64 characters.

<table><tbody><tr><td>Aliases</td><td>O</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -OrganizationalUnit &lt;String&gt;<p>
Aliases [-OU]
The entry for the organizational unit name, may not exceed 64 characters.

<table><tbody><tr><td>Aliases</td><td>OU</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>5</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -State &lt;String&gt;<p>
Aliases [-ST, -Province]
The state or province is a required entry, can contain up to 128 characters.

<table><tbody><tr><td>Aliases</td><td>ST, Province</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Surname &lt;String&gt;<p>
Aliases [-Sur]
The contact person's family name, which may not exceed 64 characters.

<table><tbody><tr><td>Aliases</td><td>Sur</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>9</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -UnstructuredName &lt;String&gt;<p>
Aliases [-UN]
Defined by the certificate authority, and may contain up to 64 characters.  Consult the certificate authority's administrator or documentation for more information.

<table><tbody><tr><td>Aliases</td><td>UN</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>14</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_
 


### Return Values

_**System.Management.Automation.PSCustomObject**_
 
Object that contains the base64data property, which can then be written to a file or submitted to CA.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> $CSR = @{
>> 	Country = "US";
>>  State = "California";
>>  City = "Palo Alto";
>>  Organization = "Hewlett-Packard";
>>  CommonName = "hpov.example.com";
>>  AlternativeName = "hpov.example.com,192.168.1.1,hpov"
>> }
>>
PS C:\> $request = New-HPOVApplianceCsr @CSR -ApplianceConnection Appliance.domain.com
PS C:\> Set-Content -path C:\dir\hpov.csr -value $request.base64Data -Force

</pre>
Create a CSR request to submit to CA.



### Related Links

* [Install-HPOVApplianceCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Install-HPOVApplianceCertificate)
* [New-HPOVApplianceSelfSignedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceSelfSignedCertificate)
* [Get-HPOVSslCertificateStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSslCertificateStatus)
* [Show-HPOVSslCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVSslCertificate)
* [Import-HPOVSslCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Import-HPOVSslCertificate)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

## New-HPOVApplianceCsr
<p>
Generate appliance CSR

### SYNTAX
<p>
<pre><code>New-HPOVApplianceCsr [-Country] &lt;Country&gt; [-State] &lt;State&gt;[ [-City] &lt;City&gt;] [-Organization] &lt;Organization&gt; [-CommonName] &lt;CommonName&gt;[ [-OrganizationalUnit] &lt;OrganizationalUnit&gt;][ [-AlternativeName] &lt;AlternativeName&gt;][ [-ContactName] &lt;ContactName&gt;][ [-Email] &lt;Email&gt;][ [-Surname] &lt;Surname&gt;][ [-GivenName] &lt;GivenName&gt;][ [-Initials] &lt;Initials&gt;][ [-DNQualifier] &lt;DNQualifier&gt;][ [-ChallengePassword] &lt;ChallengePassword&gt;][ [-UnstructuredName] &lt;UnstructuredName&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This cmdlet will create the CSR for an given appliance, to then be submitted to a CA.


### Parameters

-Country &lt;Country&gt;<p>
Aliases [-C]
The country code is a required entry and must contain only two letters.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -State &lt;State&gt;<p>
Aliases [-ST, -Province]
The state or province is a required entry, can contain up to 128 characters.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -City &lt;City&gt;<p>
Aliases [-L, -Locality]
The city or locality is a required entry, can contain up to 128 characters.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -Organization &lt;Organization&gt;<p>
Aliases [-O]
The organization name is a required entry, can contain up to 64 characters.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>4</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -CommonName &lt;CommonName&gt;<p>
Aliases [-CN]
The common name is a required entry, and can be FQDN/hostname or IPv4/IPv6 address. 

Example: "hpov.example.com"

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>5</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -OrganizationalUnit &lt;OrganizationalUnit&gt;<p>
Aliases [-OU]
The entry for the organizational unit name, may not exceed 64 characters.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>6</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -AlternativeName &lt;AlternativeName&gt;<p>
Aliases [-SAN]
An optional entry containing additional names that apply to the owner of the certificate, possibly including additional e-mail addresses, DNS names, IP addresses and other identifiers. 

Example: "hpov.example.com,hpov,192.168.1.1"

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>7</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -ContactName &lt;ContactName&gt;<p>
Aliases [-Contact]
The name of the contact person, may not exceed 64 characters.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>8</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -Email &lt;Email&gt;<p>
The contact person's email address, which may not exceed 128 characters and is of the format name@domain.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>9</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -Surname &lt;Surname&gt;<p>
Aliases [-Sur]
The contact person's family name, which may not exceed 64 characters.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>10</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -GivenName &lt;GivenName&gt;<p>
Aliases [-Giv]
The contact person's first name, which may not exceed 64 characters.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>11</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -Initials &lt;Initials&gt;<p>
The contact person's initials, which may not exceed 20 characters.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>12</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -DNQualifier &lt;DNQualifier&gt;<p>
The distinguished name qualifier, which further identifies the certificate recipient, which may not exceed 128 characters.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>13</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -ChallengePassword &lt;ChallengePassword&gt;<p>
The challenge password is a required entry and must contain a minimum of 8 characters.  If you wish to be prompted to supply the password, use an asterisk (*) character.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>14</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -UnstructuredName &lt;UnstructuredName&gt;<p>
Aliases [-UN]
Defined by the certificate authority, and may contain up to 64 characters.  Consult the certificate authority's administrator or documentation for more information.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>15</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**System.Management.Automation.PSCustomObject**_
 
Object that contains the base64data property, which can then be written to a file or submitted to CA.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> $CSR = @{
>> 	Country = "US";
>>  State = "California";
>>  City = "Palo Alto";
>>  Organization = "Hewlett-Packard";
>>  CommonName = "hpov.example.com";
>>  AlternativeName = "hpov.example.com,192.168.1.1,hpov"
>> }
>>
PS C:\> $request = New-HPOVApplianceCsr  @CSR
PS C:\> Set-Content -path C:\dir\hpov.csr -value $request.base64Data -Force

</pre>
Create a CSR request to submit to CA.



### Related Links

* [Install-HPOVApplianceCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Install-HPOVApplianceCertificate)
* [New-HPOVApplianceSelfSignedCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVApplianceSelfSignedCertificate)
* [Get-HPOVSslCertificateStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSslCertificateStatus)
* [Show-HPOVSslCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVSslCertificate)
* [Import-HPOVSslCertificate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Import-HPOVSslCertificate)


***
<div align=right><a href="#Top">Top</a></div>

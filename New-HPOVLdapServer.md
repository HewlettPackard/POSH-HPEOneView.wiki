<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
<a name="2.00"></a>
### <u>HPE OneView 2.00 Library</u>
<p>
## New-HPOVLdapServer
<p>
Define LDAP Directory Server object.
### SYNTAX
<p>
<pre><code>New-HPOVLdapServer [-Name] &lt;String&gt; [-SSLPort] &lt;Int32&gt; [-Certificate] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
A helper Cmdlet that will define an LDAP Directory Server object to be used with the New-HPOVLdapDirectory Cmdlet.

### Parameters

-Certificate &lt;Object&gt;<p>
Aliases [-cert]
Directory Server SSL Certificate, either location to Base64 Cert or multi-line string value.  If omitted, the Cmdlet will attempt to retrieve the Directory Servers Secure LDAP Certiciate.

<table><tbody><tr><td>Aliases</td><td>cert</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
Directory server name or IP Address to add.

<table><tbody><tr><td>Aliases</td><td>cert</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -SSLPort &lt;Int32&gt;<p>
Aliases [-port]
Directory Server's LDAP SSL Port.

<table><tbody><tr><td>Aliases</td><td>cert</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td>636</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**System.String**_
<p> Directory Server Name or IP Address
<p> _**System.Array**_
<p> Mutlple Directory Server Name or IP Address System.String values.
<p>### Return Values

_**HPOneView.Appliance.AuthDirectoryServer [System.Management.Automation.PSCustomObject]**_
<p> New LDAP Server Resource Object to be used with New-HPOVLdap Cmdlet.
<p> _**System.Collections.ArrayList &lt;HPOneView.Appliance.AuthDirectoryServer&gt;**_
<p> Collection of new LDAP Server Resource Object to be used with New-HPOVLdap Cmdlet.
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> $ServerA = New-HPOVLdapServer -Name servera.domain.com -Certificate C:\dir\servera.cer
</pre><p>
Define a new Directory Server, ServerA, specifying the Base64 Public Certificate and using the default LDAP SSL port 636.

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> $ServerA = New-HPOVLdapServer -Name servera.domain.com -Port 2636 -Certificate C:\dir\servera.cer
</pre><p>
Define a new Directory Server, ServerA, specifying the Base64 Public Certificate, using a custom LDAP SSL port.

 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> $dc1,$dc2 = 'dc1.mydomain.com','dc2.mydomain.com' | New-HPOVLdapServer
</pre><p>
Create two new authentication directory servers, with the Cmdlet retrieving the certificate directly from the auth servers.

### Related Links

* [Get-HPOVLap] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLap)
* [Get-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdapDirectory)
* [New-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLdapDirectory)
* [Enable-HPOVLdapLocalLogin] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Enable-HPOVLdapLocalLogin)
* [Disable-HPOVLdapLocalLogin] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Disable-HPOVLdapLocalLogin)

<div align=right><a href="#Top">Top</a></div>

<a name="1.20"></a>
### <u>HPE OneView 1.20 Library</u>
<p>
## New-HPOVLdapServer
<p>
Define LDAP Directory Server object.
### SYNTAX
<p>
<pre><code>New-HPOVLdapServer [-Name] &lt;Name&gt;[ [-SSLPort] &lt;SSLPort&gt;][ [-Certificate] &lt;Certificate&gt;] [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
A helper cmdlet that will define an LDAP Directory Server object to be used with the New-HPOVLdap cmdlet.

### Parameters

-Name &lt;Name&gt;<p>
Directory server name to add.  This value will also be used to retrieve the SSL certificate from the Directory Server if the -Certificate parameter is not used.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -SSLPort &lt;SSLPort&gt;<p>
Aliases [-port]
Directory Server's LDAP SSL Port.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td>636</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -Certificate &lt;Certificate&gt;<p>
Aliases [-cert]
Directory Server SSL Certificate, either location to Base64 Cert or multi-line string value.  If omitted, the directory server Name value will be used to connect to the Directory Server to retrieve the SSL certificate.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
<p> <p>### Return Values

_**System.Collections.Hashtable**_
<p> New LDAP Server Resource Object to be used with New-HPOVLdap CMDLET.
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> $ServerA = New-HPOVLdapServer -Name servera.domain.com -Certificate C:\dir\servera.cer
</pre><p>
Define a new Directory Server, ServerA, specifying the Base64 Public Certificate and using the default LDAP SSL port 636.

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> $ServerA = New-HPOVLdapServer -Name servera.domain.com -Port 2636 -Certificate C:\dir\servera.cer
</pre><p>
Define a new Directory Server, ServerA, specifying the Base64 Public Certificate, using a custom LDAP SSL port.

 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> $ServerA = New-HPOVLdapServer -Name servera.domain.com -Port 636
</pre><p>
Define a new Directory Server, ServerA, and the Directory Server's public Secure LDAP certificate will be retrieved online.

### Related Links

* [Get-HPOVLap] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLap)
* [Get-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdapDirectory)
* [New-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLdapDirectory)

<div align=right><a href="#Top">Top</a></div>


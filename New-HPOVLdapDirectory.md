
<a name="top"></a>

#### <a href="#110">Library Version 1.10</a>
#### <a href="#120">Library Version 1.20</a>

<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

New-HPOVLdapDirectory

#### SYNOPSIS

Add a new Directory for Authentication

#### SYNTAX

<pre><code>New-HPOVLdapDirectory [-Name] &lt;String&gt; [-AD] &lt;SwitchParameter&gt; [-RootDN] &lt;String&gt; [-SearchContext] &lt;String&gt; [-Servers] &lt;Array&gt; [-Username] &lt;String&gt; [-Password] &lt;SecureString&gt; [&lt;CommonParameters&gt;]</code></pre> 

<pre><code>New-HPOVLdapDirectory [-Name] &lt;String&gt; [-LDAP] &lt;SwitchParameter&gt; [-RootDN] &lt;String&gt; [-SearchContext] &lt;String&gt; [-Servers] &lt;Array&gt; [-Username] &lt;String&gt; [-Password] &lt;SecureString&gt; [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will create a new Directory for appliance authentication.  HP OneView currently supports either Active Directory or LDAP (e.g. OpenLDAP) for user authentication.  The New-HPOVLdapServer cmdlet is used to assist defining directory servers address, public SSL certificate and LDAP over SSL TCP port.

#### PARAMETERS

`-Name <String>`

Directory name to add.  Does not need to match LDAP/AD Directory Name, but should. 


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

 `-AD <SwitchParameter>`

Using Active Directory, which sets the authProtocol to AD and userNameField to CN 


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
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-LDAP <SwitchParameter>`

Using LDAP (i.e. OpenLDAP), which sets the authProtocol to LDAP and userNameField to UID 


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
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-RootDN <String>`

Aliases [-root] 

 Directory Base DN (E.g. dc=domian,dc=local) 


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
<td>3</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-SearchContext <String>`

Search context to begin search for Directory Group and User Account authentication. 

 E.g. ou=admins,ou=contoso 
  
 Starting with HP OneView 1.01, up to 4 search contexts can be specified seperated with the + (plus) character. 
 E.g. ou=admins,ou=contoso+ou=admingroups,ou=contoso 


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
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-Servers <Array>`

Array of Directory Servers and their settings.  Must include the following: 

  
 * Server Name (FQDN or IP) 
 * Public SSL Certificate 
 * SSL Port, if not default 636 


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
<td>5</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-Username <String>`

Aliases [-u, -user] 

 Directory Username to authenticate with. 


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
<td>6</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-Password <SecureString>`

Aliases [-p, -pass] 

 Directory Username password. 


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
<td>7</td></tr>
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

_System.Security.SecureString_

    Account Password that will be used to validate the directory.

#### OUTPUTS

_System.String_

#### RELATED LINKS

* [Get-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLdap) 
* [Get-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLdapDirectory) 
* [New-HPOVLdapServer] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLdapServer) 
* [Remove-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVLdapDirectory) 
* [Set-HPOVLdapDefaultDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVLdapDefaultDirectory) 
* [Enable-HPOVLdapLocalLogin] (https://github.com/HewlettPackard/POSH-HPOneView/Enable-HPOVLdapLocalLogin) 
* [Disable-HPOVLdapLocalLogin] (https://github.com/HewlettPackard/POSH-HPOneView/Disable-HPOVLdapLocalLogin) 
* [Get-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLdapGroup) 
* [New-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLdapGroup) 
* [Set-HPOVLdapGroupRole] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVLdapGroupRole) 
* [Remove-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVLdapGroup) 
* [Show-HPOVLdapGroups] (https://github.com/HewlettPackard/POSH-HPOneView/Show-HPOVLdapGroups)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $ServerA = New-HPOVLdapServer -Name servera.domain.com -Certificate C:\dir\servera.cer
PS C:\> $ServerB = New-HPOVLdapServer -Name serverb.domain.com -Certificate C:\dir\serverb.cer
PS C:\> New-HPOVLdapDirectory -name Domain1 -AD -rootdn 'dc=domain,dc=com' -SearchContext 'ou=admins,ou=contoso' -servers @($ServerA,$ServerB)


</pre>
Add a new directory with two directory servers.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $ServerA = New-HPOVLdapServer -Name servera.domain.com -Certificate C:\dir\servera.cer
PS C:\> $ServerB = New-HPOVLdapServer -Name serverb.domain.com -Certificate C:\dir\serverb.cer
PS C:\> $password = ConvertTo-SecureString -asplaintext "password123890" -force
PS C:\> New-HPOVLdapDirectory -name Domain1 -AD -rootdn 'dc=domain,dc=com' -SearchContext 'ou=admins,ou=contoso+ou=groups,ou=contoso' -servers @($ServerA,$ServerB) -user Domain\Administrator -password $password


</pre>
Create and validate a new Directory with multiple Search Contexts.

            
            
***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

New-HPOVLdapDirectory

#### SYNOPSIS

Add a new Directory for Authentication

#### SYNTAX

<pre><code>New-HPOVLdapDirectory [-Name] &lt;String&gt; [-AD] &lt;SwitchParameter&gt; [-RootDN] &lt;String&gt; [-SearchContext] &lt;String&gt; [-Servers] &lt;Array&gt; [-Username] &lt;String&gt; [-Password] &lt;SecureString&gt; [&lt;CommonParameters&gt;]</code></pre> 

<pre><code>New-HPOVLdapDirectory [-Name] &lt;String&gt; [-LDAP] &lt;SwitchParameter&gt; [-RootDN] &lt;String&gt; [-SearchContext] &lt;String&gt; [-Servers] &lt;Array&gt; [-Username] &lt;String&gt; [-Password] &lt;SecureString&gt; [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will create a new Directory for appliance authentication.  HP OneView currently supports either Active Directory or LDAP (e.g. OpenLDAP) for user authentication.  The New-HPOVLdapServer cmdlet is used to assist defining directory servers address, public SSL certificate and LDAP over SSL TCP port.

#### PARAMETERS

`-Name <String>`

Directory name to add.  Does not need to match LDAP/AD Directory Name, but should. 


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

 `-AD <SwitchParameter>`

Using Active Directory, which sets the authProtocol to AD and userNameField to CN 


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
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-LDAP <SwitchParameter>`

Using LDAP (i.e. OpenLDAP), which sets the authProtocol to LDAP and userNameField to UID 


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
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-RootDN <String>`

Aliases [-root] 

 Directory Base DN (E.g. dc=domian,dc=local) 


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
<td>3</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-SearchContext <String>`

Search context to begin search for Directory Group and User Account authentication. 

 E.g. ou=admins,ou=contoso 
  
 Starting with HP OneView 1.01, up to 4 search contexts can be specified seperated with the + (plus) character. 
 E.g. ou=admins,ou=contoso+ou=admingroups,ou=contoso 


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
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-Servers <Array>`

Array of Directory Servers and their settings.  Must include the following: 

  
 * Server Name (FQDN or IP) 
 * Public SSL Certificate 
 * SSL Port, if not default 636 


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
<td>5</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-Username <String>`

Aliases [-u, -user] 

 Directory Username to authenticate with. 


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
<td>6</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-Password <SecureString>`

Aliases [-p, -pass] 

 Directory Username password. 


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
<td>7</td></tr>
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

_System.Security.SecureString_

    Account Password that will be used to validate the directory.

#### OUTPUTS

_System.String_

#### RELATED LINKS

* [Get-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLdap) 
* [Get-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLdapDirectory) 
* [New-HPOVLdapServer] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLdapServer) 
* [Remove-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVLdapDirectory) 
* [Set-HPOVLdapDefaultDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVLdapDefaultDirectory) 
* [Enable-HPOVLdapLocalLogin] (https://github.com/HewlettPackard/POSH-HPOneView/Enable-HPOVLdapLocalLogin) 
* [Disable-HPOVLdapLocalLogin] (https://github.com/HewlettPackard/POSH-HPOneView/Disable-HPOVLdapLocalLogin) 
* [Get-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLdapGroup) 
* [New-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLdapGroup) 
* [Set-HPOVLdapGroupRole] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVLdapGroupRole) 
* [Remove-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVLdapGroup) 
* [Show-HPOVLdapGroups] (https://github.com/HewlettPackard/POSH-HPOneView/Show-HPOVLdapGroups)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $ServerA = New-HPOVLdapServer -Name servera.domain.com -Certificate C:\dir\servera.cer
PS C:\> $ServerB = New-HPOVLdapServer -Name serverb.domain.com -Certificate C:\dir\serverb.cer
PS C:\> New-HPOVLdapDirectory -name Domain1 -AD -rootdn 'dc=domain,dc=com' -SearchContext 'ou=admins,ou=contoso' -servers @($ServerA,$ServerB)


</pre>
Add a new directory with two directory servers.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $ServerA = New-HPOVLdapServer -Name servera.domain.com -Certificate C:\dir\servera.cer
PS C:\> $ServerB = New-HPOVLdapServer -Name serverb.domain.com -Certificate C:\dir\serverb.cer
PS C:\> $password = ConvertTo-SecureString -asplaintext "password123890" -force
PS C:\> New-HPOVLdapDirectory -name Domain1 -AD -rootdn 'dc=domain,dc=com' -SearchContext 'ou=admins,ou=contoso+ou=groups,ou=contoso' -servers @($ServerA,$ServerB) -user Domain\Administrator -password $password


</pre>
Create and validate a new Directory with multiple Search Contexts.

            
            
***
<div align=right><a href="#Top">Top</a></div>



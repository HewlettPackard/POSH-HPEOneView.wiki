<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

New-HPOVLdapDirectory

#### SYNOPSIS

Add a new Directory for Authentication

#### SYNTAX

<pre><code> New-HPOVLdapDirectory [-Name] &lt;String&gt; [-AD] &lt;SwitchParameter&gt; [-BaseDN] &lt;String&gt; [-Servers] &lt;Array&gt; [-Username] &lt;String&gt; [-Password] &lt;SecureString&gt; [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVLdapDirectory [-Name] &lt;String&gt; [-OpenLDAP] &lt;SwitchParameter&gt; [-BaseDN] &lt;String&gt; [-UserAttribute] &lt;String&gt; [-OrganizationalUnits] &lt;Array&gt; [-Servers] &lt;Array&gt; [-Username] &lt;String&gt; [-Password] &lt;SecureString&gt; [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will create a new Directory for appliance authentication.  HPE OneView currently supports either Active Directory or LDAP (e.g. OpenLDAP) for user authentication.  The New-HPOVLdapServer Cmdlet is used to assist defining directory servers address, public SSL certificate and LDAP over SSL TCP port.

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


`-OpenLDAP <SwitchParameter>`

	Aliases [-LDAP] 

  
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


`-BaseDN <String>`

	Aliases [-Root, -RootDN] 

  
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


`-UserAttribute <String>`

	Deprecated parameter.  Attribute is now controlled via either the -OpenLDAP and -AD parameter switches. 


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


`-OrganizationalUnits <Array>`

	OpenLDAP OU's to begin search for Directory Group and User Account authentication. 

 E.g. ou=admins,ou=contoso 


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
<td>6</td></tr>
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
  
 Default Value: ${Global:ConnectedSessions} | ? Default 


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
_**System.Security.SecureString**_
 <p> Account Password that will be used to validate the directory.
 <p>

#### OUTPUTS
_**HPOneView.Appliance.AuthDirectory [System.Management.Automation.PSCustomObject]**_
 <p> Configured Authentication Directory
 <p> _**System.Collections.ArrayList <HPOneView.Appliance.AuthDirectory>**_
 <p> Multiple configured Authentication Directories
 <p>
#### RELATED LINKS

* [Get-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdap) 
* [Get-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdapDirectory) 
* [New-HPOVLdapServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLdapServer) 
* [Remove-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLdapDirectory) 
* [Set-HPOVLdapDefaultDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVLdapDefaultDirectory) 
* [Enable-HPOVLdapLocalLogin] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Enable-HPOVLdapLocalLogin) 
* [Disable-HPOVLdapLocalLogin] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Disable-HPOVLdapLocalLogin) 
* [Get-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdapGroup) 
* [New-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLdapGroup) 
* [Set-HPOVLdapGroupRole] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVLdapGroupRole) 
* [Remove-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLdapGroup) 
* [Show-HPOVLdapGroups] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVLdapGroups)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $ServerA,$ServerB = servera.domain.com,serverb.domain.com | New-HPOVLdapServer
PS C:\> New-HPOVLdapDirectory -name Domain1 -AD -basedn 'dc=domain,dc=com' -servers $ServerA,$ServerB -Username MyAdminAccount@domain.com


</pre>
Add a new directory with two directory servers, and be prompted for your directory account password.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

New-HPOVLdapDirectory

#### SYNOPSIS

Add a new Directory for Authentication

#### SYNTAX

<pre><code> New-HPOVLdapDirectory [-Name] &lt;String&gt; [-AD] &lt;SwitchParameter&gt; [-RootDN] &lt;String&gt; [-SearchContext] &lt;String&gt; [-Servers] &lt;Array&gt; [-Username] &lt;String&gt; [-Password] &lt;SecureString&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVLdapDirectory [-Name] &lt;String&gt; [-LDAP] &lt;SwitchParameter&gt; [-RootDN] &lt;String&gt; [-SearchContext] &lt;String&gt; [-Servers] &lt;Array&gt; [-Username] &lt;String&gt; [-Password] &lt;SecureString&gt;  [&lt;CommonParameters&gt;]</code></pre>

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
_**System.Security.SecureString**_
 <p> Account Password that will be used to validate the directory.
 <p>

#### OUTPUTS
_**System.String**_
 <p> <p>
#### RELATED LINKS

* [Get-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdap) 
* [Get-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdapDirectory) 
* [New-HPOVLdapServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLdapServer) 
* [Remove-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLdapDirectory) 
* [Set-HPOVLdapDefaultDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVLdapDefaultDirectory) 
* [Enable-HPOVLdapLocalLogin] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Enable-HPOVLdapLocalLogin) 
* [Disable-HPOVLdapLocalLogin] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Disable-HPOVLdapLocalLogin) 
* [Get-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdapGroup) 
* [New-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLdapGroup) 
* [Set-HPOVLdapGroupRole] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVLdapGroupRole) 
* [Remove-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLdapGroup) 
* [Show-HPOVLdapGroups] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVLdapGroups)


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



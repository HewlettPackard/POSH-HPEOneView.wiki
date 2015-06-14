
<a name="top"></a>

#### <a href="#110">Library Version 1.10</a>
#### <a href="#120">Library Version 1.20</a>

<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Show-HPOVLdapGroups

#### SYNOPSIS

List Directory Groups from the configured LDAP Directory.

#### SYNTAX

<pre><code>Show-HPOVLdapGroups [-UserName] &lt;String&gt; [-password] &lt;SecureString&gt; [-authProvider] &lt;String&gt; [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will display the groups found when specifying the appropriate configured directory.  The displayed Directory Groups can then be used to define new Directory Group Role assignment on the appliance with the New-HPOVLdapGroup cmdlet.

#### PARAMETERS

`-UserName <String>`

Aliases [-u] 

 Username to authenticate with 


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

 `-password <SecureString>`

Aliases [-p] 

 User account password 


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
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-authProvider <String>`

Aliases [-d, -domain, -directory] 

 Configured LDAP Directory Domain Name 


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

 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_System.Security.SecureString_

    Directory User Account password

#### OUTPUTS

_System.Array_

Formatted table displaying found directory groups.


#### RELATED LINKS

* [Get-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLdapGroup) 
* [New-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLdapGroup) 
* [Remove-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVLdapGroup) 
* [Set-HPOVLdapGroupRole] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVLdapGroupRole) 
* [Get-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLdap) 
* [New-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLdap) 
* [Remove-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVLdap)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Show-HPOVLdapGroups -u 'Sarah Peterson' -d Domain1

</pre>
Get list of Directory Groups from Domain1 and prompt for password.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $password = convertto-securestring -asplaintext "password123890" -force
PS C:\> Show-HPOVLdapGroups -u 'Sarah Peterson' -p $password -d Domain99


</pre>
Automate list of Directory Groups from Domain99 with the provided password.

            
            
***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Show-HPOVLdapGroups

#### SYNOPSIS

List Directory Groups from the configured LDAP Directory.

#### SYNTAX

<pre><code>Show-HPOVLdapGroups [-UserName] &lt;String&gt; [-password] &lt;SecureString&gt; [-authProvider] &lt;String&gt; [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will display the groups found when specifying the appropriate configured directory.  The displayed Directory Groups can then be used to define new Directory Group Role assignment on the appliance with the New-HPOVLdapGroup cmdlet.

#### PARAMETERS

`-UserName <String>`

Aliases [-u] 

 Username to authenticate with 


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

 `-password <SecureString>`

Aliases [-p] 

 User account password 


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
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-authProvider <String>`

Aliases [-d, -domain, -directory] 

 Configured LDAP Directory Domain Name 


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

 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_System.Security.SecureString_

    Directory User Account password.

#### OUTPUTS

_HPOneView.Appliance.AuthDirectoryGroup [System.String]_

Authentication Directory Group

 
_System.Array_

Array of Authentication Directory Groups found.


#### RELATED LINKS

* [Get-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLdapGroup) 
* [New-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLdapGroup) 
* [Remove-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVLdapGroup) 
* [Set-HPOVLdapGroupRole] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVLdapGroupRole) 
* [Get-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLdap) 
* [Get-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLdapDirectory) 
* [New-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLdapDirectory) 
* [Remove-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVLdapDirectory)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Show-HPOVLdapGroups -u 'Sarah Peterson' -d Domain1

</pre>
Get list of Directory Groups from Domain1 and prompt for password.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $password = convertto-securestring -asplaintext "password123890" -force
PS C:\> Show-HPOVLdapGroups -u 'Sarah Peterson' -p $password -d Domain99


</pre>
Automate list of Directory Groups from Domain99 with the provided password.

            
            
***
<div align=right><a href="#Top">Top</a></div>



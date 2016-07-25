<a name="top"></a>
#### <a href="#1.20">Library Version 1.20</a>
<a name="1.20"></a>
### <u>HPE OneView 1.20 Library</u>

## Show-HPOVLdapGroups
<p>
List Directory Groups from the configured LDAP Directory.

### SYNTAX
<p>
<pre><code>Show-HPOVLdapGroups [-UserName] &lt;UserName&gt; [-password] &lt;password&gt; [-authProvider] &lt;authProvider&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This cmdlet will display the groups found when specifying the appropriate configured directory.  The displayed Directory Groups can then be used to define new Directory Group Role assignment on the appliance with the New-HPOVLdapGroup cmdlet.


### Parameters

-UserName &lt;UserName&gt;<p>
Aliases [-u]
Username to authenticate with

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -password &lt;password&gt;<p>
Aliases [-p]
User account password

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -authProvider &lt;authProvider&gt;<p>
Aliases [-d, -domain, -directory]
Configured LDAP Directory Domain Name

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Security.SecureString**_
 Directory User Account password.


### Return Values

_**HPOneView.Appliance.AuthDirectoryGroup [System.String]**_
 Authentication Directory Group

 _**System.Array**_
 Array of Authentication Directory Groups found.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Show-HPOVLdapGroups -u 'Sarah Peterson' -d Domain1
</pre>
Get list of Directory Groups from Domain1 and prompt for password.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> $password = convertto-securestring -asplaintext "password123890" -force
PS C:\> Show-HPOVLdapGroups -u 'Sarah Peterson' -p $password -d Domain99

</pre>
Automate list of Directory Groups from Domain99 with the provided password.



### Related Links

* [Get-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdapGroup)
* [New-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLdapGroup)
* [Remove-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLdapGroup)
* [Set-HPOVLdapGroupRole] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVLdapGroupRole)
* [Get-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdap)
* [Get-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdapDirectory)
* [New-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLdapDirectory)
* [Remove-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLdapDirectory)


***
<div align=right><a href="#Top">Top</a></div>


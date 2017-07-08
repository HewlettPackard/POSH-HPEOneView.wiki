<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## New-HPOVLdapGroup
<p>
Add a new Directory Group to appliance.

### SYNTAX
<p>
<pre><code>New-HPOVLdapGroup [-Directory] &lt;Object&gt; [-Group] &lt;Object&gt; [-Roles] &lt;Array&gt; [-Username] &lt;String&gt;[ [-Password] &lt;Object&gt;][ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This cmdlet provides the ability to add a new Directory Group to the appliance.  You can use the Show-HPOVLdapGroups to retrieve a list of avialable Directory Groups from the specified Directory.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Directory &lt;Object&gt;<p>
Aliases [-d, -domain, -AuthProvider]
LDAP/Active Directory Domain object.

<table><tbody><tr><td>Aliases</td><td>d, domain, authProvider</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Group &lt;Object&gt;<p>
Aliases [-g, -GroupName, -name]
Directroy Group to add.  Can either be a string value of a Cononical Name of directory group, or object from Show-HPOVLdapGroups.

<table><tbody><tr><td>Aliases</td><td>g, GroupName, name</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Password &lt;Object&gt;<p>
Aliases [-p]
Directory User account password.  Can be System.String or SecureString object.

<table><tbody><tr><td>Aliases</td><td>p</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Roles &lt;Array&gt;<p>
Aliases [-r, -role]
The role(s) to assign to the Directroy Group, in System.Collections.ArrayList  format.  Accepted values are:

	* Read only
	* Infrastructure administrator
	* Server administrator
	* Storage administrator
	* Network administrator
	* Backup administrator

e.g. $roles = "Server administrator","Network administrator"

<table><tbody><tr><td>Aliases</td><td>r, role</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Username &lt;String&gt;<p>
Aliases [-u]
Directory Username to authenticate with

<table><tbody><tr><td>Aliases</td><td>u</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.SecureString**_
 Directory User Account password



### Return Values

_**System.Management.Automation.PSCustomObject**_
 
New LDAP Group object with role assignment(s)


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> New-HPOVLdapGroup -d Domain1 -GroupName "MY Directory Group1" -roles @("Server administrator") -u 'Sarah Peterson'
</pre>
Add "MY Directory Group1" from Domain1 with Server Administrator role and prompt for password for group validation.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> $roles = "Server administrator","Backup administrator"
PS C:\> $password = convertto-securestring -asplaintext "password123890" -force
PS C:\> New-HPOVLdapGroup -d Domain1 -GroupName "MY Directory Group1" -roles $roles -u 'Sarah Peterson' -p $password

</pre>
Add "MY Directory Group1" from Domain1 with Server and Backup administrator roles, and specify password for group validation.



### Related Links

* [Show-HPOVLdapGroups](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVLdapGroups)
* [Get-HPOVLdapGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdapGroup)
* [Remove-HPOVLdapGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLdapGroup)
* [Set-HPOVLdapGroupRole](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVLdapGroupRole)
* [Get-HPOVLdapDirectory](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdapDirectory)
* [New-HPOVLdapDirectory](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLdapDirectory)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## New-HPOVLdapGroup
<p>
Add a new Directory Group to appliance.

### SYNTAX
<p>
<pre><code>New-HPOVLdapGroup [-Directory] &lt;Object&gt; [-Group] &lt;Object&gt; [-Roles] &lt;Array&gt; [-Username] &lt;String&gt;[ [-Password] &lt;Object&gt;][ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This cmdlet provides the ability to add a new Directory Group to the appliance.  You can use the Show-HPOVLdapGroups to retrieve a list of avialable Directory Groups from the specified Directory.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Directory &lt;Object&gt;<p>
Aliases [-d, -domain, -AuthProvider]
LDAP/Active Directory Domain object.

<table><tbody><tr><td>Aliases</td><td>d, domain, authProvider</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Group &lt;Object&gt;<p>
Aliases [-g, -GroupName, -name]
Directroy Group to add.  Can either be a string value of a Cononical Name of directory group, or object from Show-HPOVLdapGroups.

<table><tbody><tr><td>Aliases</td><td>g, GroupName, name</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Password &lt;Object&gt;<p>
Aliases [-p]
Directory User account password.  Can be System.String or SecureString object.

<table><tbody><tr><td>Aliases</td><td>p</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Roles &lt;Array&gt;<p>
Aliases [-r, -role]
The role(s) to assign to the Directroy Group, in System.Collections.ArrayList  format.  Accepted values are:

* Read only
* Infrastructure administrator
* Server administrator
* Storage administrator
* Network administrator
* Backup administrator

e.g. $roles = "Server administrator","Network administrator"

<table><tbody><tr><td>Aliases</td><td>r, role</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Username &lt;String&gt;<p>
Aliases [-u]
Directory Username to authenticate with

<table><tbody><tr><td>Aliases</td><td>u</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.SecureString**_
 Directory User Account password



### Return Values

_**System.Management.Automation.PSCustomObject**_
 
New LDAP Group object with role assignment(s)


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> New-HPOVLdapGroup -d Domain1 -GroupName "MY Directory Group1" -roles @("Server administrator") -u 'Sarah Peterson'
</pre>
Add "MY Directory Group1" from Domain1 with Server Administrator role and prompt for password for group validation.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> $roles = "Server administrator","Backup administrator"
PS C:\> $password = convertto-securestring -asplaintext "password123890" -force
PS C:\> New-HPOVLdapGroup -d Domain1 -GroupName "MY Directory Group1" -roles $roles -u 'Sarah Peterson' -p $password

</pre>
Add "MY Directory Group1" from Domain1 with Server and Backup administrator roles, and specify password for group validation.



### Related Links

* [Show-HPOVLdapGroups](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVLdapGroups)
* [Get-HPOVLdapGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdapGroup)
* [Remove-HPOVLdapGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLdapGroup)
* [Set-HPOVLdapGroupRole](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVLdapGroupRole)
* [Get-HPOVLdapDirectory](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdapDirectory)
* [New-HPOVLdapDirectory](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLdapDirectory)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## New-HPOVLdapGroup
<p>
Add a new Directory Group to appliance.

### SYNTAX
<p>
<pre><code>New-HPOVLdapGroup [-authProvider] &lt;String&gt; [-GroupName] &lt;String&gt; [-Roles] &lt;Array&gt; [-UserName] &lt;String&gt; [-Password] &lt;SecureString&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This Cmdlet provides the ability to add a new Directory Group to the appliance.  You can use the Show-HPOVLdapGroups to retrieve a list of avialable Directory Groups from the specified Directory.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -GroupName &lt;String&gt;<p>
Aliases [-g, -group, -name]
Directroy Group to add

<table><tbody><tr><td>Aliases</td><td>g, group, name</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Password &lt;SecureString&gt;<p>
Aliases [-p]
Directory User account password

<table><tbody><tr><td>Aliases</td><td>p</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>4</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Roles &lt;Array&gt;<p>
Aliases [-r, -role]
The role(s) to assign to the Directroy Group, in System.Array format.  Accepted values are:

* Read only
* Infrastructure administrator
* Server administrator
* Storage administrator
* Network administrator
* Backup administrator

e.g. $roles = "Server administrator","Network administrator"

<table><tbody><tr><td>Aliases</td><td>r, role</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -UserName &lt;String&gt;<p>
Aliases [-u]
Directory Username to authenticate with

<table><tbody><tr><td>Aliases</td><td>u</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -authProvider &lt;String&gt;<p>
Aliases [-d, -domain, -directory]
LDAP/Active Directory Domain Name

<table><tbody><tr><td>Aliases</td><td>d, domain, directory</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.SecureString**_
 Directory User Account password



### Return Values

_**System.Management.Automation.PSCustomObject**_
 
New LDAP Group object with role assignment(s).



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> New-HPOVLdapGroup -d Domain1 -GroupName "MY Directory Group1" -roles @("Server administrator") -u 'Sarah Peterson'
</pre>
Add "MY Directory Group1" from Domain1 with Server Administrator role and prompt for password for group validation.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> $roles = "Server administrator","Backup administrator"
PS C:\> $password = convertto-securestring -asplaintext "password123890" -force
PS C:\> New-HPOVLdapGroup -d Domain1 -GroupName "MY Directory Group1" -roles $roles -u 'Sarah Peterson' -p $password

</pre>
Add "MY Directory Group1" from Domain1 with Server and Backup administrator roles, and specify password for group validation.



### Related Links

* [Show-HPOVLdapGroups](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVLdapGroups)
* [Get-HPOVLdapGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdapGroup)
* [Remove-HPOVLdapGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLdapGroup)
* [Set-HPOVLdapGroupRole](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVLdapGroupRole)
* [Get-HPOVLdap](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdap)
* [New-HPOVLdap](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLdap)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

## New-HPOVLdapGroup
<p>
Add a new Directory Group to appliance.

### SYNTAX
<p>
<pre><code>New-HPOVLdapGroup [-authProvider] &lt;authProvider&gt; [-GroupName] &lt;GroupName&gt; [-Roles] &lt;Roles&gt; [-UserName] &lt;UserName&gt; [-Password] &lt;Password&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This cmdlet provides the ability to add a new Directory Group to the appliance.  You can use the Show-HPOVLdapGroups to retrieve a list of avialable Directory Groups from the specified Directory.


### Parameters

-authProvider &lt;authProvider&gt;<p>
Aliases [-d, -domain, -directory]
LDAP/Active Directory Domain Name

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -GroupName &lt;GroupName&gt;<p>
Aliases [-g, -group, -name]
Directroy Group to add

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -Roles &lt;Roles&gt;<p>
Aliases [-r, -role]
The role(s) to assign to the Directroy Group, in System.Array format.  Accepted values are:

    • Read only
    • Infrastructure administrator
    • Server administrator
    • Storage administrator
    • Network administrator
    • Backup administrator

e.g. $roles = "Server administrator","Network administrator"

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -UserName &lt;UserName&gt;<p>
Aliases [-u]
Username to authenticate with

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>4</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -Password &lt;Password&gt;<p>
Aliases [-p]
User account password

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>5</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.SecureString**_
 Directory User Account password


### Return Values

_**System.Management.Automation.PSCustomObject**_
 
New LDAP Group object with role assignment(s).



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> New-HPOVLdapGroup -d Domain1 -GroupName "MY Directory Group1" -roles @("Server administrator") -u 'Sarah Peterson'
</pre>
Add "MY Directory Group1" from Domain1 with Server Administrator role and prompt for password for group validation.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> $roles = "Server administrator","Backup administrator"
PS C:\> $password = convertto-securestring -asplaintext "password123890" -force
PS C:\> New-HPOVLdapGroup -d Domain1 -GroupName "MY Directory Group1" -roles $roles -u 'Sarah Peterson' -p $password

</pre>
Add "MY Directory Group1" from Domain1 with Server and Backup administrator roles, and specify password for group validation.



### Related Links

* [Show-HPOVLdapGroups](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVLdapGroups)
* [Get-HPOVLdapGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdapGroup)
* [Remove-HPOVLdapGroup](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLdapGroup)
* [Set-HPOVLdapGroupRole](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVLdapGroupRole)
* [Get-HPOVLdap](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdap)
* [New-HPOVLdap](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLdap)


***
<div align=right><a href="#Top">Top</a></div>

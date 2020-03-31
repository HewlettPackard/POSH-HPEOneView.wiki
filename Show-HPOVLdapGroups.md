:information_source: <strong>Note:</strong> This Wiki is no longer the source for HPE OneView PowerShell Library documentation.  The new location is <a href="https://hpe-docs.gitbook.io/posh-hponeview/">here</a>.

Please update your local offline help system using `Get-Help <ModuleName>` to dwonload the latest offline help contents.
 <h4><a href="#5.00">Library Version 5.00</a></h4>
 <h4><a href="#4.20">Library Version 4.20</a></h4>
 <h4><a href="#4.10">Library Version 4.10</a></h4>
 <a name="
"></a>

### <u>HPE OneView 
 Library</u>

## 5.00
<p>
Show-HPOVLdapGroups

### Syntax
<p>
<pre><code>Show-HPOVLdapGroups [-Directory] &lt;Object&gt; [[-UserName] &lt;String&gt;] [[-Password] &lt;System.Security.SecureString&gt;] [[-GroupName] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Show-HPOVLdapGroups [-Directory] &lt;Object&gt; [[-Credential] &lt;PSCredential&gt;] [[-GroupName] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Description
<p>
This Cmdlet will display the available Authentication Directory security groups.  The displayed Directory Groups can then be used to define new Directory Group Role assignment on the appliance with the New-HPOVLdapGroup Cmdlet.

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Specify one or more [HPOneView.Appliance.Connection] object(s) or Name property value(s).

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>True</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Credential &lt;PSCredential&gt;<p>
Use this parameter if you want to provide a PSCredential object instead.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Directory &lt;Object&gt;<p>
The configured LDAP Directory object on the appliance.

<table><tbody><tr><td>Aliases</td><td>d, domain, AuthProvider</td></tr><tr><td>Required?</td><td>True</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -GroupName &lt;String&gt;<p>
Provide the name of the Directory Group to search for.  If omitted, all found Directory Groups will be returned.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>True</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Password &lt;System.Security.SecureString&gt;<p>
User account password

<table><tbody><tr><td>Aliases</td><td>p</td></tr><tr><td>Required?</td><td>True</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -UserName &lt;String&gt;<p>
Username to authenticate with

<table><tbody><tr><td>Aliases</td><td>u</td></tr><tr><td>Required?</td><td>True</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Security.SecureString**_

 Directory User Account password



### Return Values

_**HPOneView.Appliance.AuthDirectoryGroup [System.Management.Automation.PSCustomObject]**_

 

Authentication Directory Group

 _**System.Collections.ArrayList&lt;HPOneView.Appliance.AuthDirectoryGroup&gt;**_

 

Array of Authentication Directory Groups found



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Show-HPOVLdapGroups -u "Sarah Peterson" -d Domain1</pre>
Get list of Directory Groups from Domain1 and prompt for password.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
$password = ConvertTo-SecureString -asplaintext "password123890" -force
$Directory = Get-HPOVLdapDirectory "Domain99"
Show-HPOVLdapGroups -u "Sarah Peterson" -p $password -d $Directory</pre>
Automate list of Directory Groups from Domain99 with the provided password.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
$password = ConvertTo-SecureString -asplaintext "password123890" -force
$Directory = Get-HPOVLdapDirectory "Domain99"
Show-HPOVLdapGroups -u "Sarah Peterson" -p $password -d $Directory -GroupName "Admins"</pre>
Automate list of Directory Groups from Domain99 with the provided password, searching for group names that contain "Admins".



### Related Links

* [Online: ](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Online: )


***
<div align=right><a href="#Top">Top</a></div>
 <a name="
"></a>

### <u>HPE OneView 
 Library</u>

## 4.20
<p>
Show-HPOVLdapGroups

### Syntax
<p>
<pre><code>Show-HPOVLdapGroups [-Directory] &lt;Object&gt; [-UserName] &lt;String&gt; [-Password] &lt;SecureString&gt; [-GroupName] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Show-HPOVLdapGroups [-Directory] &lt;Object&gt; [[-Credential] &lt;PSCredential&gt;] [-GroupName] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Description
<p>
This cmdlet will display the available Authentication Directory security groups.  The displayed Directory Groups can then be used to define new Directory Group Role assignment on the appliance with the New-HPOVLdapGroup cmdlet.

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Credential &lt;PSCredential&gt;<p>
Use this parameter if you want to provide a PSCredential object instead.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Directory &lt;Object&gt;<p>
Aliases [-d, -domain, -AuthProvider]

The configured LDAP Directory object on the appliance.

<table><tbody><tr><td>Aliases</td><td>d, domain, AuthProvider</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -GroupName &lt;String&gt;<p>
Provide the name of the Directory Group to search for.  If omitted, all found Directory Groups will be returned.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Password &lt;SecureString&gt;<p>
Aliases [-p]

User account password

<table><tbody><tr><td>Aliases</td><td>p</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -UserName &lt;String&gt;<p>
Aliases [-u]

Username to authenticate with

<table><tbody><tr><td>Aliases</td><td>u</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Security.SecureString**_

 Directory User Account password



### Return Values

_**HPOneView.Appliance.AuthDirectoryGroup [System.Management.Automation.PSCustomObject]**_

 

Authentication Directory Group

 _**System.Collections.ArrayList&lt;HPOneView.Appliance.AuthDirectoryGroup&gt;**_

 

Array of Authentication Directory Groups found



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Show-HPOVLdapGroups -u "Sarah Peterson" -d Domain1
</pre>
Get list of Directory Groups from Domain1 and prompt for password.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
$password = convertto-SecureString -asplaintext "password123890" -force
$Directory = Get-HPOVLdapDirectory "Domain99"
Show-HPOVLdapGroups -u "Sarah Peterson" -p $password -d $Directory

</pre>
Automate list of Directory Groups from Domain99 with the provided password.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
$password = convertto-SecureString -asplaintext "password123890" -force
$Directory = Get-HPOVLdapDirectory "Domain99"
Show-HPOVLdapGroups -u "Sarah Peterson" -p $password -d $Directory -GroupName "Admins"

</pre>
Automate list of Directory Groups from Domain99 with the provided password, searching for group names that contain "Admins".



### Related Links



***
<div align=right><a href="#Top">Top</a></div>
 <a name="
"></a>

### <u>HPE OneView 
 Library</u>

## 4.10
<p>
Show-HPOVLdapGroups

### Syntax
<p>
<pre><code>Show-HPOVLdapGroups [-Directory] &lt;Object&gt; [-UserName] &lt;String&gt; [-Password] &lt;SecureString&gt; [-GroupName] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Show-HPOVLdapGroups [-Directory] &lt;Object&gt; [[-Credential] &lt;PSCredential&gt;] [-GroupName] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Description
<p>
This cmdlet will display the available Authentication Directory security groups.  The displayed Directory Groups can then be used to define new Directory Group Role assignment on the appliance with the New-HPOVLdapGroup cmdlet.

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Credential &lt;PSCredential&gt;<p>
Use this parameter if you want to provide a PSCredential object instead.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Directory &lt;Object&gt;<p>
Aliases [-d, -domain, -AuthProvider]

The configured LDAP Directory object on the appliance.

<table><tbody><tr><td>Aliases</td><td>d, domain, AuthProvider</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -GroupName &lt;String&gt;<p>
Provide the name of the Directory Group to search for.  If omitted, all found Directory Groups will be returned.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Password &lt;SecureString&gt;<p>
Aliases [-p]

User account password

<table><tbody><tr><td>Aliases</td><td>p</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -UserName &lt;String&gt;<p>
Aliases [-u]

Username to authenticate with

<table><tbody><tr><td>Aliases</td><td>u</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Security.SecureString**_

 Directory User Account password



### Return Values

_**HPOneView.Appliance.AuthDirectoryGroup [System.Management.Automation.PSCustomObject]**_

 

Authentication Directory Group

 _**System.Collections.ArrayList&lt;HPOneView.Appliance.AuthDirectoryGroup&gt;**_

 

Array of Authentication Directory Groups found



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Show-HPOVLdapGroups -u "Sarah Peterson" -d Domain1
</pre>
Get list of Directory Groups from Domain1 and prompt for password.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
$password = convertto-SecureString -asplaintext "password123890" -force
$Directory = Get-HPOVLdapDirectory "Domain99"
Show-HPOVLdapGroups -u "Sarah Peterson" -p $password -d $Directory

</pre>
Automate list of Directory Groups from Domain99 with the provided password.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
$password = convertto-SecureString -asplaintext "password123890" -force
$Directory = Get-HPOVLdapDirectory "Domain99"
Show-HPOVLdapGroups -u "Sarah Peterson" -p $password -d $Directory -GroupName "Admins"

</pre>
Automate list of Directory Groups from Domain99 with the provided password, searching for group names that contain "Admins".



### Related Links



***
<div align=right><a href="#Top">Top</a></div>

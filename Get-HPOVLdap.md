<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVLdap

#### SYNOPSIS

List Global Authentication Directory settings.

#### SYNTAX

<pre><code> Get-HPOVLdap [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVLdap [-Export] &lt;SwitchParameter&gt; [-Save] &lt;String&gt; [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will display the global authentication directory settings configured on the appliance.  It will show if local logins are enabled, default authentication directory name, and configured authentication directory names.

#### PARAMETERS


`-Export <SwitchParameter>`

	Aliases [-x] 

 Export the configured directories to individual files. 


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


`-Save <String>`

	Aliases [-location] 

 Directory where the exported configured directories will be saved to.  A filename of '{appliance_name}_globalSettings.json' will be created. 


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
<td>false</td></tr>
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
_**None.  You cannot pipe objects to this Cmdlet.**_
 <p> <p>

#### OUTPUTS
_**HPOneView.Appliance.AuthGlobalDirectoryConfiguration [System.Management.Automation.PSCustomObject]**_
 <p> Global Authentication Settings object.
 <p>
#### RELATED LINKS

* [Get-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdapDirectory) 
* [New-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLdapDirectory) 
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
        
PS C:\> Get-HPOVLdap
Allow Local Login Default Directory Configured Directories
----------------- ----------------- ----------------------
True              domain1           {domain1, domain2}
True              domain2           {domain1, domain2}


</pre>
View the Global Authentication Directory configuration for all connected appliances.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVLdap -export -save c:\directory

</pre>
Export the Global Authentication Directory configuration settings.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVLdap

#### SYNOPSIS

List Global Authentication Directory settings.

#### SYNTAX

<pre><code> Get-HPOVLdap [[-Name] &lt;String&gt;] [[-Report] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVLdap [-Export] &lt;SwitchParameter&gt; [-Save] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will display the global authentication directory settings configured on the appliance.  It will show if local logins are enabled, default authentication directory name, and configured authentication directory names.

#### PARAMETERS


`-Name [<String>]`

	Deprecated parameter. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Report [<SwitchParameter>]`

	Deprecated parameter. 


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


`-Export <SwitchParameter>`

	Aliases [-x] 

 Export the configured directories to individual files. 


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


`-Save <String>`

	Aliases [-location] 

 Directory where the exported configured directories will be saved to.  A filename of '{appliance_name}_globalSettings.json' will be created. 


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
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**HPOneView.Appliance.AuthGlobalDirectoryConfiguration [System.Management.Automation.PSCustomObject]**_
 <p> Global Authentication Settings object.
 <p>
#### RELATED LINKS

* [Get-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdapDirectory) 
* [New-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLdapDirectory) 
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
        
PS C:\> Get-HPOVLdap
Allow Local Login Default Directory Configured Directories
----------------- ----------------- ----------------------
True              domain1           {domain1, domain2}


</pre>
View the Global Authentication Directory configuration.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVLdap -export -save c:\directory

</pre>
Export the Global Authentication Directory configuration settings.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVLdap

#### SYNOPSIS

List configured LDAP or Active Directory configuration.

#### SYNTAX

<pre><code> Get-HPOVLdap [[-Name] &lt;String&gt;] [[-Report] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVLdap [-Export] &lt;SwitchParameter&gt; [-Save] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

List the configured LDAP or Active Directory configuration on the appliance.  Provide a Directory Name to view only its specific configuration.

Directory information can be exported to a file in order to save the configuration.

#### PARAMETERS


`-Name [<String>]`

	Aliases [-directory, -domain] 

 LDAP/Active Directory Domain Name 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Report [<SwitchParameter>]`

	 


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


`-Export <SwitchParameter>`

	Aliases[-x] 

 Export the configured directories to individual files.  Each configured directory will be saved in it's own export file. 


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


`-Save <String>`

	Aliases[-location] 

 Directory where the exported configured directories will be saved to. 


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
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Single LDAP Directory
 <p> _**System.Array**_
 <p> Multiple LDAP Directories
 <p>
#### RELATED LINKS

* [New-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLdap) 
* [Remove-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLdap) 
* [Get-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdapGroup) 
* [New-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLdapGroup) 
* [Set-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVLdapGroup) 
* [Remove-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLdapGroup) 
* [Show-HPOVLdapGroups] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVLdapGroups)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVLdap -Name 'Domain1'
type             : LoginDomainConfigVersion2Dto
name             : domain1
loginDomain      : 1
credential       :
authProtocol     : AD
useSsl           : True
top              : dc=domain,dc=local
org              : cn=users
userNameField    : CN
directoryServers : {@{type=LoginDomainDirectoryServerInfoDto; directoryServerIpAddress=server.domain.local;
                    directoryServerCertificateBase64Data=-----BEGIN CERTIFICATE-----
                    MIIGAzCCBOugAwIBAgITRgAAAALxWdnp89qzNgAAAAAAAjANBgkqhkiG9w0BAQ0FADBQMRMwEQYK
                    CZImiZPyLGQBGRYDbmV0MRowGAYKCZImiZPyLGQBGRYKbHluY2gtaG9tZTEdMBsGA1UEAxMUbHlu
                    Y2gtaG9tZS1TRVJWRVItQ0EwHhcNMTQwMTAyMDUxNjU1WhcNMTUwMTAyMDUxNjU1WjAgMR4wHAYD
                    VQQDExVzZXJ2ZXIubHluY2gtaG9tZS5uZXQwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIB
                    AQDJgJq9RiL/QEd0gvrh6Tpi1Mt8MTjQNsLCqm/ApxWp98UWyWOlLF7f3HbKM0cPgS7OmmxhuTIB
                    1ilNvfV0MsR7QfQQx9rbObVstRbSfMi7/KqcYuZ0wD09oterO7BONz6OPzfg03vv7S008H4QQWaM
                    GzSn8ZcZDR0aZa0OoDFkeK5JKTlL9qrC2QPniFBvH0j35QYrE499z3YufbCjFo/e7QN33Rgq/LyS
                    0P3ISZZvj9gIjd0dnf5g5cgm7324W9HfFUXTHSMBmoJzAU8hgJXVLM2w9VTwR04yJrMjlq8BdT9R
                    9jG/kMT8NOa3fYM+UV2hXef/09OrTgLrIrscV5gvAgMBAAGjggMEMIIDADAvBgkrBgEEAYI3FAIE
                    Ih4gAEQAbwBtAGEAaQBuAEMAbwBuAHQAcgBvAGwAbABlAHIwHQYDVR0lBBYwFAYIKwYBBQUHAwIG
                    CCsGAQUFBwMBMA4GA1UdDwEB/wQEAwIFoDB4BgkqhkiG9w0BCQ8EazBpMA4GCCqGSIb3DQMCAgIA
                    gDAOBggqhkiG9w0DBAICAIAwCwYJYIZIAWUDBAEqMAsGCWCGSAFlAwQBLTALBglghkgBZQMEAQIw
                    CwYJYIZIAWUDBAEFMAcGBSsOAwIHMAoGCCqGSIb3DQMHMB0GA1UdDgQWBBTzS7eI/kEJGyUxDB88
                    2gXk1/EQQDAfBgNVHSMEGDAWgBQBB8+gSYZx5fUEeegENM+kto3rsjCB1AYDVR0fBIHMMIHJMIHG
                    oIHDoIHAhoG9bGRhcDovLy9DTj1seW5jaC1ob21lLVNFUlZFUi1DQSxDTj1zZXJ2ZXIsQ049Q0RQ
                    LENOPVB1YmxpYyUyMEtleSUyMFNlcnZpY2VzLENOPVNlcnZpY2VzLENOPUNvbmZpZ3VyYXRpb24s
                    REM9bHluY2gtaG9tZSxEQz1uZXQ/Y2VydGlmaWNhdGVSZXZvY2F0aW9uTGlzdD9iYXNlP29iamVj
                    dENsYXNzPWNSTERpc3RyaWJ1dGlvblBvaW50MIHJBggrBgEFBQcBAQSBvDCBuTCBtgYIKwYBBQUH
                    MAKGgalsZGFwOi8vL0NOPWx5bmNoLWhvbWUtU0VSVkVSLUNBLENOPUFJQSxDTj1QdWJsaWMlMjBL
                    ZXklMjBTZXJ2aWNlcyxDTj1TZXJ2aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPWx5bmNoLWhvbWUs
                    REM9bmV0P2NBQ2VydGlmaWNhdGU/YmFzZT9vYmplY3RDbGFzcz1jZXJ0aWZpY2FpaW9uQXV0aG9y
                    aXR5MEEGA1UdEQQ6MDigHwYJKwYBBAGCNxkBoBIEEBJBcmkfVidBoacg3B9AZcWCFXNlcnZlci5s
                    eW5jaC1ob21lLm5ldDANBgkqhkiG9w0BAQ0FAAOCAQEASvYMkxnrVPZi6mRy8/ImR5i1dukWadzM
                    /F/KBQJ0NY4CIfGJbaRdDHeUQNswUYcFh9gBGqaJ58K5oRs4Zuel5jrFCXvUdD2zzY9TW6xe5Zap
                    luKQYabN8EHH/n4xXQK3KnqdIP55N4p0ihGTg0/t+SzDyKDD6C1uK1/pGbGP0IJZWSN2JrgteZtd
                    un01H6gExI0bmg6h55L1nqbtcMXhgeM7GOi0XzGyIqq5/ExN7E+9gi9JmV5D6o08dWUfxFdtZW0n
                    aq2fweqIPvQ9/hOioB6eyncJKJEN6ur2sGKZXxCpFcLHl4QvbIgeTubCxsTfXOKYI4mP0K9KT4il
                    wPN3WQ==
                    -----END CERTIFICATE-----
                    ; directoryServerSSLPortNumber=636; directoryServerCertificateStatus=Yes; serverStatus=true;
                    uri=/rest/logindomains/1; category=users; created=2014-01-03T21:15:13.410Z;
                    modified=2014-01-03T21:15:13.411Z; eTag=2014-01-03T21:15:13.411Z}}
uri              : /rest/logindomains/1
category         : users
created          : Thu Jan 02 05:37:41 GMT 2014
modified         : Thu Jan 02 05:37:41 GMT 2014
eTag             : Thu Jan 02 05:37:41 GMT 2014


</pre>
View the Domain1 directory configuration
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVLdap -report
Local Login Default Directory Configured Directories
----------- ----------------- ----------------------
Enabled     domain1           {domain1}

Directory Name    Directory Type Root               Search Context
--------------    -------------- ----               --------------
domain1 (default) AD             dc=domain,dc=local cn=users

Server Hostname\IP  SSL Port
------------------  --------
server.domain.local 636


</pre>
View detailed directory information.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

New-HPOVLdapServer

#### SYNOPSIS

Define LDAP Directory Server object.

#### SYNTAX

<pre><code> New-HPOVLdapServer [-Name] &lt;String&gt; [[-SSLPort] &lt;Int32&gt;] [[-Certificate] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

A helper Cmdlet that will define an LDAP Directory Server object to be used with the New-HPOVLdapDirectory Cmdlet.

#### PARAMETERS


`-Name <String>`

	Directory server name or IP Address to add. 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-SSLPort [<Int32>]`

	Aliases [-port] 

 Directory Server's LDAP SSL Port. 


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
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>636 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Certificate [<Object>]`

	Aliases [-cert] 

 Directory Server SSL Certificate, either location to Base64 Cert or multi-line string value.  If omitted, the Cmdlet will attempt to retrieve the Directory Servers Secure LDAP Certiciate. 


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
_**System.String**_
 <p> Directory Server Name or IP Address
 <p> _**System.Array**_
 <p> Mutlple Directory Server Name or IP Address System.String values.
 <p>

#### OUTPUTS
_**HPOneView.Appliance.AuthDirectoryServer [System.Management.Automation.PSCustomObject]**_
 <p> New LDAP Server Resource Object to be used with New-HPOVLdap Cmdlet.
 <p> _**System.Collections.ArrayList <HPOneView.Appliance.AuthDirectoryServer>**_
 <p> Collection of new LDAP Server Resource Object to be used with New-HPOVLdap Cmdlet.
 <p>
#### RELATED LINKS

* [Get-HPOVLap] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLap) 
* [Get-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdapDirectory) 
* [New-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLdapDirectory) 
* [Enable-HPOVLdapLocalLogin] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Enable-HPOVLdapLocalLogin) 
* [Disable-HPOVLdapLocalLogin] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Disable-HPOVLdapLocalLogin)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $ServerA = New-HPOVLdapServer -Name servera.domain.com -Certificate C:\dir\servera.cer

</pre>
Define a new Directory Server, ServerA, specifying the Base64 Public Certificate and using the default LDAP SSL port 636.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $ServerA = New-HPOVLdapServer -Name servera.domain.com -Port 2636 -Certificate C:\dir\servera.cer

</pre>
Define a new Directory Server, ServerA, specifying the Base64 Public Certificate, using a custom LDAP SSL port.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $dc1,$dc2 = 'dc1.mydomain.com','dc2.mydomain.com' | New-HPOVLdapServer

</pre>
Create two new authentication directory servers, with the Cmdlet retrieving the certificate directly from the auth servers.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

New-HPOVLdapServer

#### SYNOPSIS

Define LDAP Directory Server object.

#### SYNTAX

<pre><code> New-HPOVLdapServer [-Name] &lt;String&gt; [[-SSLPort] &lt;Int32&gt;] [[-Certificate] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

A helper cmdlet that will define an LDAP Directory Server object to be used with the New-HPOVLdap cmdlet.

#### PARAMETERS


`-Name <String>`

	Directory server name to add.  This value will also be used to retrieve the SSL certificate from the Directory Server if the -Certificate parameter is not used. 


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


`-SSLPort [<Int32>]`

	Aliases [-port] 

 Directory Server's LDAP SSL Port. 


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
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>636 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Certificate [<Object>]`

	Aliases [-cert] 

 Directory Server SSL Certificate, either location to Base64 Cert or multi-line string value.  If omitted, the directory server Name value will be used to connect to the Directory Server to retrieve the SSL certificate. 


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
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Collections.Hashtable**_
 <p> New LDAP Server Resource Object to be used with New-HPOVLdap CMDLET.
 <p>
#### RELATED LINKS

* [Get-HPOVLap] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLap) 
* [Get-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdapDirectory) 
* [New-HPOVLdapDirectory] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLdapDirectory)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $ServerA = New-HPOVLdapServer -Name servera.domain.com -Certificate C:\dir\servera.cer

</pre>
Define a new Directory Server, ServerA, specifying the Base64 Public Certificate and using the default LDAP SSL port 636.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $ServerA = New-HPOVLdapServer -Name servera.domain.com -Port 2636 -Certificate C:\dir\servera.cer

</pre>
Define a new Directory Server, ServerA, specifying the Base64 Public Certificate, using a custom LDAP SSL port.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $ServerA = New-HPOVLdapServer -Name servera.domain.com -Port 636

</pre>
Define a new Directory Server, ServerA, and the Directory Server's public Secure LDAP certificate will be retrieved online.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

New-HPOVLdapServer

#### SYNOPSIS

Define LDAP Directory Server object.

#### SYNTAX

<pre><code> New-HPOVLdapServer [-Name] &lt;String&gt; [[-SSLPort] &lt;Int32&gt;] [-Certificate] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

A helper cmdlet that will define an LDAP Directory Server object to be used with the New-HPOVLdap cmdlet.

#### PARAMETERS


`-Name <String>`

	Directory server name to add. 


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


`-SSLPort [<Int32>]`

	Aliases [-port] 

 Directory Server's LDAP SSL Port. 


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
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>636 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Certificate <Object>`

	Aliases [-cert] 

 Directory Server SSL Certificate, either location to Base64 Cert or multi-line string value. 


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
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Collections.Hashtable**_
 <p> New LDAP Server Resource Object to be used with New-HPOVLdap CMDLET.
 <p>
#### RELATED LINKS

* [New-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLdap) 
* [Get-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdap)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $ServerA = New-HPOVLdapServer -Name servera.domain.com -Certificate C:\dir\servera.cer

</pre>
Define a new Directory Server, ServerA, specifying the Base64 Public Certificate and using the default LDAP SSL port 636.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $ServerA = New-HPOVLdapServer -Name servera.domain.com -Port 2636 -Certificate C:\dir\servera.cer

</pre>
Define a new Directory Server, ServerA, specifying the Base64 Public Certificate, using a custom LDAP SSL port.

            
            

***
<div align=right><a href="#Top">Top</a></div>



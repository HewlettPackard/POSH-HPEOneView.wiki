<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVLdapDirectory

#### SYNOPSIS

Get configured Authentication Directories

#### SYNTAX

<pre><code> Get-HPOVLdapDirectory [[-Name] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVLdapDirectory [-Export] &lt;String&gt; [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will retrieve the configured authentication directory(ies) configured on the appliance.

#### PARAMETERS


`-Name [<String>]`

	The specific authentication directory name. 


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


`-Export <String>`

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
_**HPOneView.Appliance.AuthDirectory [System.Management.Automation.PSCustomObject]**_
 <p> Authentication Directory settings object.
 <p> _**System.Collections.ArrayList <HPOneView.Appliance.AuthDirectory>**_
 <p> Multiple Authentication Directory settings objects.
 <p>
#### RELATED LINKS

* [Get-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdap) 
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
        
PS C:\> Get-HPOVLdapDirectory
Appliance    Name    Type Root              Search Context         Directory Servers
---------    ----    ---- ----              --------------         -----------------
MyAppliance1 domain1 AD   dc=domain1,dc=com ou=Admins,ou=domain1... {dc1.domain1.com:636, dc2.domain1.com:636}
MyAppliance1 domain2 AD   dc=domain2,dc=com ou=Admins,ou=domain2... {dc1.domain2.com:636, 10.1.2.1:636}
MyAppliance2 domain1 AD   dc=domain1,dc=com ou=Admins,ou=domain1... {dc1.domain1.com:636, dc2.domain1.com:636}
MyAppliance2 domain2 AD   dc=domain2,dc=com ou=Admins,ou=domain2... {dc1.domain2.com:636, 10.1.2.1:636}


</pre>
View the configured authentication directories, for all connected appliances.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVLdap -export -save c:\directory

</pre>
Export the Global Directory Configuration settings.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVLdapDirectory

#### SYNOPSIS

Get configured Authentication Directories

#### SYNTAX

<pre><code> Get-HPOVLdapDirectory [[-Name] &lt;String&gt;] [[-Report] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVLdapDirectory [-Export] &lt;SwitchParameter&gt; [-Save] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will retrieve the configured authentication directory(ies) configured on the appliance.

#### PARAMETERS


`-Name [<String>]`

	The specific authentication directory name. 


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

 Directory where the exported configured directories will be saved to.  A filename of '{directory_name}.json' will be created. 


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
_**HPOneView.Appliance.AuthDirectory [System.Management.Automation.PSCustomObject]**_
 <p> Authentication Directory settings object.
 <p> _**System.Array**_
 <p> Multiple Authentication Directory settings objects.
 <p>
#### RELATED LINKS

* [Get-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLdap) 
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
        
PS C:\> Get-HPOVLdapDirectory
Name        Type Root              Search Context         Directory Servers
----        ---- ----              --------------         -----------------
domain1     AD   dc=domain1,dc=com ou=Admins,ou=domain1... {dc1.domain1.com:636, dc2.domain1.com:636}
domain2     AD   dc=domain2,dc=com ou=Admins,ou=domain2... {dc1.domain2.com:636, 10.1.2.1:636}


</pre>
View the configured authentication directories.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVLdap -export -save c:\directory

</pre>
Export the Global Directory Configuration settings.

            
            

***
<div align=right><a href="#Top">Top</a></div>



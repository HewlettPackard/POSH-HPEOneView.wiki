<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Set-HPOVUser

#### SYNOPSIS

Modify an existing user account.

#### SYNTAX

<pre><code> Set-HPOVUser [-UserName] &lt;String&gt; [[-Password] &lt;String&gt;] [[-FullName] &lt;String&gt;] [[-Roles] &lt;Array&gt;] [[-EmailAddress] &lt;String&gt;] [[-OfficePhone] &lt;String&gt;] [[-MobilePhone] &lt;String&gt;] [[-Enabled] &lt;SwitchParameter&gt;] [[-Disabled] &lt;SwitchParameter&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVUser [-UserObject] &lt;Object&gt; [[-Password] &lt;String&gt;] [[-FullName] &lt;String&gt;] [[-Roles] &lt;Array&gt;] [[-EmailAddress] &lt;String&gt;] [[-OfficePhone] &lt;String&gt;] [[-MobilePhone] &lt;String&gt;] [[-Enabled] &lt;SwitchParameter&gt;] [[-Disabled] &lt;SwitchParameter&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Modify or update an existing local user account on the management appliance.  This Cmdlet will not update the password or roles of the currently logged in user account.  To update your HPE OneView appliance local account's password, please use the Set-HPOVUserPassword Cmdlet.

#### PARAMETERS


`-UserObject <Object>`

	The object of the user account to be updated. 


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


`-UserName <String>`

	The name or object of the user account to be updated. 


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


`-Password [<String>]`

	New password for the user account.  Passwords must be at least 8 characters. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-FullName [<String>]`

	Updated Full Name of the User Account. 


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


`-Roles [<Array>]`

	An array list of roles to assign the user to.  Allowed values are: 

  
 * Infrastructure Administrator 
 * Read Only 
 * Backup Administrator 
 * Network Administrator 
 * Server Administrator 
 * Storage administrator 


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


`-EmailAddress [<String>]`

	Updated Email Address of the User Account. 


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


`-OfficePhone [<String>]`

	Updated office phone of the User Account. 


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


`-MobilePhone [<String>]`

	Updated mobile phone number 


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
<td>7</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Enabled [<SwitchParameter>]`

	Enable the local user account. 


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
<td>8</td></tr>
<tr>
<td>Default value</td>
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Disabled [<SwitchParameter>]`

	Disable the local user account. 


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
<td>9</td></tr>
<tr>
<td>Default value</td>
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ApplianceConnection [<Object>]`

	Aliases [-Appliance] 

  
 Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used. 
  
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
<td>true (ByPropertyName)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**HPOneView.Appliance.User [System.Management.Automation.PSCustomObject]**_
 <p> HPE OneView local user account object.
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> If successful, returns a user resource.
 <p>
#### RELATED LINKS

* [Get-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVUser) 
* [New-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVUser) 
* [Set-HPOVUserPassword] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserPassword) 
* [Remove-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVUser) 
* [Get-HPOVRole] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVRole) 
* [Set-HPOVUserRole] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserRole) 
* [Show-HPOVUserSession] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVUserSession)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Set-HPOVUser -Username Sally -Roles @("server administrator","network administrator")

</pre>
Update the user account 'Sally' with new roles.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Set-HPOVUser -Username Sally -Password NewP@ssw0rd

</pre>
Update the user account 'Sally' with a new password.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Set-HPOVUser

#### SYNOPSIS

Modify an existing user account.

#### SYNTAX

<pre><code> Set-HPOVUser [-userName] &lt;String&gt; [[-password] &lt;String&gt;] [[-fullName] &lt;String&gt;] [[-roles] &lt;Array&gt;] [[-emailAddress] &lt;String&gt;] [[-officePhone] &lt;String&gt;] [[-mobilePhone] &lt;String&gt;] [[-enabled] &lt;SwitchParameter&gt;] [[-disabled] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Modify or update an existing local user account on the management appliance.  This cmdlet will not update the password or roles of the currently logged in user account.  To update your HP OneView appliance local account's password, please use the Set-HPOVUserPassword cmdlet.

#### PARAMETERS


`-userName <String>`

	The name of the new user account to be modified. 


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


`-password [<String>]`

	OPTIONAL. New password for the user account. 

 Passwords must be at least 8 characters. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-fullName [<String>]`

	OPTIONAL. Updated Full Name of the User Account. 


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


`-roles [<Array>]`

	An array list of roles to assign the user to.  Allowed values are: 

  
    * Infrastructure Administrator 
    * Read Only 
    * Backup Administrator 
    * Network Administrator 
    * Server Administrator 
    * Storage administrator 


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
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>@() </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-emailAddress [<String>]`

	OPTIONAL. Updated Email Address of the User Account. 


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


`-officePhone [<String>]`

	OPTIONAL. Updated office phone of the User Account. 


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


`-mobilePhone [<String>]`

	Optional mobile phone number 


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
<td>7</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-enabled [<SwitchParameter>]`

	OPTIONAL. Enable the local user account. 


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


`-disabled [<SwitchParameter>]`

	OPTIONAL. Disable the local user account. 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None. You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> If successful, returns a user resource.
 <p>
#### RELATED LINKS

* [Get-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVUser) 
* [New-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVUser) 
* [Set-HPOVUserPassword] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserPassword) 
* [Remove-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVUser) 
* [Get-HPOVRole] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVRole) 
* [Set-HPOVUserRole] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserRole) 
* [Show-HPOVUserSession] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVUserSession)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Set-HPOVUser -username Sally -roles @("server administrator","network administrator")

</pre>
Update the user account 'Sally' with new roles.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Set-HPOVUser -username Sally -password NewP@ssw0rd

</pre>
Update the user account 'Sally' with a new password.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Set-HPOVUser

#### SYNOPSIS

Modify an existing user account.

#### SYNTAX

<pre><code> Set-HPOVUser [-userName] &lt;String&gt; [[-password] &lt;String&gt;] [[-fullName] &lt;String&gt;] [[-roles] &lt;Array&gt;] [[-emailAddress] &lt;String&gt;] [[-officePhone] &lt;String&gt;] [[-mobilePhone] &lt;String&gt;] [[-enabled] &lt;SwitchParameter&gt;] [[-disabled] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Modify or update an existing local user account on the management appliance.  This cmdlet will not update the password or roles of the currently logged in user account.  To update your HP OneView appliance local account's password, please use the Set-HPOVUserPassword cmdlet.

#### PARAMETERS


`-userName <String>`

	The name of the new user account to be modified. 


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


`-password [<String>]`

	OPTIONAL. New password for the user account. 

 Passwords must be at least 8 characters. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-fullName [<String>]`

	OPTIONAL. Updated Full Name of the User Account. 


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


`-roles [<Array>]`

	An array list of roles to assign the user to.  Allowed values are: 

  
 * Infrastructure Administrator 
 * Read Only 
 * Backup Administrator 
 * Network Administrator 
 * Server Administrator 
 * Storage administrator 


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
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>@() </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-emailAddress [<String>]`

	OPTIONAL. Updated Email Address of the User Account. 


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


`-officePhone [<String>]`

	OPTIONAL. Updated office phone of the User Account. 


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


`-mobilePhone [<String>]`

	Optional mobile phone number 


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
<td>7</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-enabled [<SwitchParameter>]`

	OPTIONAL. Enable the local user account. 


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


`-disabled [<SwitchParameter>]`

	OPTIONAL. Disable the local user account. 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None. You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> If successful, returns a user resource.
 <p>
#### RELATED LINKS

* [Get-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVUser) 
* [New-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVUser) 
* [Set-HPOVUserPassword] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserPassword) 
* [Remove-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVUser) 
* [Get-HPOVRole] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVRole) 
* [Set-HPOVUserRole] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserRole) 
* [Show-HPOVUserSession] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVUserSession)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Set-HPOVUser -username Sally -roles @("server administrator","network administrator")

</pre>
Update the user account 'Sally' with new roles.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Set-HPOVUser -username Sally -password NewP@ssw0rd

</pre>
Update the user account 'Sally' with a new password.

            
            

***
<div align=right><a href="#Top">Top</a></div>



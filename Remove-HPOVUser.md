<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Remove-HPOVUser

#### SYNOPSIS

Remove a user account.

#### SYNTAX

<pre><code> Remove-HPOVUser [-Name] &lt;Object&gt; [[-ApplianceConnection] &lt;Object&gt;] [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Remove a specific local user account from the management appliance

#### PARAMETERS


`-Name <Object>`

	Aliases [-u, -user, -username] 

 The name or object of the user account to be removed. 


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


`-WhatIf [<SwitchParameter>]`

	 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Confirm [<SwitchParameter>]`

	 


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
_**HPOneView.Appliance.User [System.Management.Automation.PSCustomObject]**_
 <p> HPE OneView local user account object.
 <p>

#### OUTPUTS
_**System.String**_
 <p> Success message if user was deleted.
 <p>
#### RELATED LINKS

* [Get-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVUser) 
* [New-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVUser) 
* [Set-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUser) 
* [Set-HPOVUserPassword] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserPassword) 
* [Get-HPOVRole] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVRole) 
* [Set-HPOVUserRole] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserRole) 
* [Show-HPOVUserSession] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVUserSession)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVUser Sally | Remove-HPOVUser

</pre>
Retrieve 'Sally' user account using Get-HPOVUser, then pipe it to Remove-HPOVUser.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Remove-HPOVUser

#### SYNOPSIS

Remove a user account.

#### SYNTAX

<pre><code> Remove-HPOVUser [-userName] &lt;String&gt; [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Remove a specific local user account from the management appliance

#### PARAMETERS


`-userName <String>`

	The name of the new user account to be created. 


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


`-WhatIf [<SwitchParameter>]`

	 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Confirm [<SwitchParameter>]`

	 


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
_**System.String**_
 <p> Success message if user was deleted.
 <p>
#### RELATED LINKS

* [Get-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVUser) 
* [New-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVUser) 
* [Set-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUser) 
* [Set-HPOVUserPassword] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserPassword) 
* [Get-HPOVRole] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVRole) 
* [Set-HPOVUserRole] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserRole) 
* [Show-HPOVUserSession] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVUserSession)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Remove-HPOVUser Sally

</pre>
Remove Sally's user account.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Remove-HPOVUser

#### SYNOPSIS

Remove a user account.

#### SYNTAX

<pre><code> Remove-HPOVUser [-userName] &lt;String&gt; [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Remove a specific local user account from the management appliance

#### PARAMETERS


`-userName <String>`

	The name of the new user account to be created. 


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


`-WhatIf [<SwitchParameter>]`

	 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Confirm [<SwitchParameter>]`

	 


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
_**System.String**_
 <p> Success message if user was deleted.
 <p>
#### RELATED LINKS

* [Get-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVUser) 
* [New-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVUser) 
* [Set-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUser) 
* [Set-HPOVUserPassword] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserPassword) 
* [Get-HPOVRole] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVRole) 
* [Set-HPOVUserRole] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserRole) 
* [Show-HPOVUserSession] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVUserSession)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Remove-HPOVUser Sally

</pre>
Remove Sally's user account.

            
            

***
<div align=right><a href="#Top">Top</a></div>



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

<pre><code> Remove-HPOVUser [-userName] &lt;String&gt; [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Remove a specific local user account from the management appliance

#### PARAMETERS


`-userName <String>`

	 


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
_**None.  You cannot pipe objects to this Cmdlet.**_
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



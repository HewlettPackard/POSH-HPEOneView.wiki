<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVRole

#### SYNOPSIS

Get role of user.

#### SYNTAX

<pre><code> Get-HPOVRole  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Deprecated Cmdlet as of v2.0.  Please use the Get-HPOVUser Cmdlet to retrieve User Roles.

#### PARAMETERS


`- <>`

	 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td></td></tr>
<tr>
<td>Position?</td>
<td></td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td></td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td></td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.**_
 <p> <p>

#### OUTPUTS
_**None.**_
 <p> <p>
#### RELATED LINKS

* [Set-HPOVUserRole] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserRole) 
* [Get-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVUser) 
* [New-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVUser) 
* [Set-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUser)


#### EXAMPLES
        
<pre>
        
 

</pre>


            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVRole

#### SYNOPSIS

Get role of user.

#### SYNTAX

<pre><code> Get-HPOVRole [-Name] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Display the role the specified user account is assigned to.

#### PARAMETERS


`-Name <String>`

	The name of the user account to have a role assigned. 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**HPOneView.Appliance.UserRole [System.Management.Automation.PSCustomObject]**_
 <p> Single Role
 <p> _**System.Array**_
 <p>       Multiple Roles
 <p>
#### RELATED LINKS

* [Set-HPOVUserRole] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserRole) 
* [Get-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVUser) 
* [New-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVUser) 
* [Set-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUser)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVRole Sally

</pre>
Get the assigned role(s) for Sally's user account.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVRole

#### SYNOPSIS

Get role of user.

#### SYNTAX

<pre><code> Get-HPOVRole [-Name] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Display the role the specified user account is assigned to.

#### PARAMETERS


`-Name <String>`

	The name of the user account to have a role assigned. 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Single Role
 <p> _**System.Array**_
 <p> Multiple Roles
 <p>
#### RELATED LINKS

* [Set-HPOVUserRole] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserRole) 
* [Get-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVUser) 
* [New-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVUser) 
* [Set-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUser)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVRole Sally

</pre>
Get the assigned role(s) for Sally's user account.

            
            

***
<div align=right><a href="#Top">Top</a></div>



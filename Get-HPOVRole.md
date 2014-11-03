<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Get-HPOVRole

#### SYNOPSIS

Get role of user.

#### SYNTAX
<pre><code>
Get-HPOVRole [-Name] &lt;String&gt; [&lt;CommonParameters&gt;]
</code></pre>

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

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

    Single Role

    
 
_System.Array_

          Multiple Roles

    

#### RELATED LINKS

* [Set-HPOVUserRole] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVUserRole) 
* [Get-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVUser) 
* [New-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVUser) 
* [Set-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVUser)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVRole Sally

</pre></code>
Get the assigned role(s) for Sally's user account.

            
            
***
<div align=right><a href="#Top">Top</a></div>


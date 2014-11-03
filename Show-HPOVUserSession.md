<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Show-HPOVUserSession

#### SYNOPSIS

Display user logon sessions.

#### SYNTAX
<pre><code>
Show-HPOVUserSession [&lt;CommonParameters&gt;]
</code></pre>

#### DESCRIPTION
This cmdlet will display the currently logged in users and their session information.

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

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Array_

    Formatted table output showing the current user sessions to the appliance.

    

#### RELATED LINKS

* [Set-HPOVUserRole] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVUserRole) 
* [Get-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVUser) 
* [New-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVUser) 
* [Set-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVUser)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Show-HPOVUserSession

</pre></code>
Display all current user session information from the appliance.

            
            
***
<div align=right><a href="#Top">Top</a></div>



<a name="top"></a>

#### <a href="#110">Library Version 1.10</a>
#### <a href="#120">Library Version 1.20</a>

<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Set-HPOVAlertAssignToUser

#### SYNOPSIS

Assign an alert to a user.

#### SYNTAX

<pre><code>Set-HPOVAlertAssignToUser [-alertUri] &lt;String&gt; [[-assignedToUser] &lt;String&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Assign the specifed alert to the specified user

#### PARAMETERS

`-alertUri <String>`

The alert to be modified 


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

 `-assignedToUser [<String>]`

The user this alert is to be assigned to.  The alert will be assigned to no user if this parameter is omitted. 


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

 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_None. You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

The updated alert.


#### RELATED LINKS

* [Get-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVAlert) 
* [Set-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVAlert) 
* [Clear-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/Clear-HPOVAlert)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Set-AlertAssignToUser /rest/alerts/11 John

</pre>
Assign alert to user John using the URI of the account.

            
            
***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Set-HPOVAlertAssignToUser

#### SYNOPSIS

Assign an alert to a user.

#### SYNTAX

<pre><code>Set-HPOVAlertAssignToUser [-alertUri] &lt;String&gt; [[-assignedToUser] &lt;String&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Assign the specifed alert to the specified user

#### PARAMETERS

`-alertUri <String>`

The alert to be modified 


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

 `-assignedToUser [<String>]`

The user this alert is to be assigned to.  The alert will be assigned to no user if this parameter is omitted. 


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

 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_None. You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

The updated alert.


#### RELATED LINKS

* [Get-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVAlert) 
* [Set-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVAlert) 
* [Clear-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/Clear-HPOVAlert)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Set-AlertAssignToUser /rest/alerts/11 John

</pre>
Assign alert to user John using the URI of the account.

            
            
***
<div align=right><a href="#Top">Top</a></div>



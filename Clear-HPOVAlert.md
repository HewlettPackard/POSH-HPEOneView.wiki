
<a name="top"></a>

#### <a href="#110">Library Version 1.10</a>
#### <a href="#120">Library Version 1.20</a>

<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Clear-HPOVAlert

#### SYNOPSIS

Clear an alert.

#### SYNTAX

<pre><code>Clear-HPOVAlert [-alertUri] &lt;String&gt; [[-cleared] &lt;Boolean&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Clear the specifed alert

#### PARAMETERS

`-alertUri <String>`

The alert to be cleared 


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

 `-cleared [<Boolean>]`

This parameter is being deprecated.  Please use 'Set-HPOVAlert' to modify an Alerts State. 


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
<td>True </td></tr>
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

The updated alert.


#### RELATED LINKS

* [Get-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVAlert) 
* [Set-HPOVAlertAssignToUser] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVAlertAssignToUser)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Clear-HPOVAlert /rest/alerts/11

</pre>
Clears the alert.

            
            
***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Clear-HPOVAlert

#### SYNOPSIS

Clear an alert.

#### SYNTAX

<pre><code>Clear-HPOVAlert [-alertUri] &lt;String&gt; [[-cleared] &lt;Boolean&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Clear the specifed alert

#### PARAMETERS

`-alertUri <String>`

The alert to be cleared 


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

 `-cleared [<Boolean>]`

This parameter is being deprecated.  Please use 'Set-HPOVAlert' to modify an Alerts State. 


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
<td>True </td></tr>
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

The updated alert.


#### RELATED LINKS

* [Get-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVAlert) 
* [Set-HPOVAlertAssignToUser] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVAlertAssignToUser)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Clear-HPOVAlert /rest/alerts/11

</pre>
Clears the alert.

            
            
***
<div align=right><a href="#Top">Top</a></div>



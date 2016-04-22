<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Clear-HPOVAlert

#### SYNOPSIS

[DEPRECATED] Clear an Alert status.

#### SYNTAX

<pre><code> Clear-HPOVAlert  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

DEPRECATED as of 2.0.  Please use Set-HPOVAlert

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
_**None**_
 <p> <p>
#### RELATED LINKS

* [Get-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAlert) 
* [Set-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVAlert)


#### EXAMPLES
        
<pre>
        
 

</pre>


            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Clear-HPOVAlert

#### SYNOPSIS

Clear an alert.

#### SYNTAX

<pre><code> Clear-HPOVAlert [-alertUri] &lt;String&gt; [[-cleared] &lt;Boolean&gt;]  [&lt;CommonParameters&gt;]</code></pre>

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
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> The updated alert.
 <p>
#### RELATED LINKS

* [Get-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAlert) 
* [Set-HPOVAlertAssignToUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVAlertAssignToUser)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Clear-HPOVAlert /rest/alerts/11

</pre>
Clears the alert.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Clear-HPOVAlert

#### SYNOPSIS

Clear an alert.

#### SYNTAX

<pre><code> Clear-HPOVAlert [-alertUri] &lt;String&gt; [[-cleared] &lt;Boolean&gt;]  [&lt;CommonParameters&gt;]</code></pre>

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
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> The updated alert.
 <p>
#### RELATED LINKS

* [Get-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAlert) 
* [Set-HPOVAlertAssignToUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVAlertAssignToUser)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Clear-HPOVAlert /rest/alerts/11

</pre>
Clears the alert.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVUser

#### SYNOPSIS

Retrieve user account resource(s).

#### SYNTAX

<pre><code> Get-HPOVUser [[-Name] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Get a local user account on the management appliance, and display it's properties.  The account password will not be displayed.

#### PARAMETERS


`-Name [<String>]`

	The name of the new user account to display. 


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
<td>2</td></tr>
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
_**HPOneView.Appliance.User [System.Management.Automation.PSCustomObject]**_
 <p> Single User resource.
 <p> _**System.Collections.ArrayList <HPOneView.Appliance.User>**_
 <p> Multiple User resourses, or formatted table displaying a report of user accounts.
 <p> _**User Account Information**_
 <p> <p>
#### RELATED LINKS

* [New-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVUser) 
* [Set-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUser) 
* [Set-HPOVUserPassword] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserPassword) 
* [Remove-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVUser) 
* [Show-HPOVUserSession] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVUserSession)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVUser

</pre>
List all user accounts from all connected appliances.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVUser "Sally"

</pre>
List Sally's user account from MyAppliance.domain.com.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVUser

#### SYNOPSIS

Retrieve user account resource(s).

#### SYNTAX

<pre><code> Get-HPOVUser [[-Name] &lt;String&gt;] [[-Report] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Get a local user account on the management appliance, and display it's properties.  The account password will not be displayed.

#### PARAMETERS


`-Name [<String>]`

	The name of the new user account to display. 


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

	Generate a report of defined user accounts in a table format. 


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
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p>       Single User resource.
 <p> _**System.Array**_
 <p>       Multiple User resourses, or formatted table displaying a report of user accounts.
 <p> _**User Account Information**_
 <p> <p>
#### RELATED LINKS

* [New-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVUser) 
* [Set-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUser) 
* [Set-HPOVUserPassword] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserPassword) 
* [Remove-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVUser) 
* [Show-HPOVUserSession] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVUserSession)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVUser

</pre>
List all user accounts
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVUser "Sally"

</pre>
List Sally's user account

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVUser

#### SYNOPSIS

Retrieve user account resource(s).

#### SYNTAX

<pre><code> Get-HPOVUser [[-Name] &lt;String&gt;] [[-Report] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Get a local user account on the management appliance, and display it's properties.  The account password will not be displayed.

#### PARAMETERS


`-Name [<String>]`

	The name of the new user account to display. 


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

	Generate a report of defined user accounts in a table format. 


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
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Single User resource.
 <p> _**System.Array**_
 <p> Multiple User resourses, or formatted table displaying a report of user accounts.
 <p> _**User Account Information**_
 <p> <p>
#### RELATED LINKS

* [New-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVUser) 
* [Set-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUser) 
* [Set-HPOVUserPassword] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserPassword) 
* [Remove-HPOVUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVUser) 
* [Show-HPOVUserSession] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVUserSession)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVUser

</pre>
List all user accounts
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVUser "Sally"

</pre>
List Sally's user account

            
            

***
<div align=right><a href="#Top">Top</a></div>



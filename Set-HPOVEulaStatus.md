<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Set-HPOVEulaStatus

#### SYNOPSIS

Accept the EULA and set support access for the specified appliance.

#### SYNTAX

<pre><code> Set-HPOVEulaStatus [-Appliance] &lt;String&gt; [-SupportAccess] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Accept the EULA and set support access for the specified appliance.

#### PARAMETERS


`-Appliance <String>`

	The FQDN or IP Address of an HPE OneView appliance must be provided. 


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


`-SupportAccess <String>`

	Set to 'yes' to allow HP suport access to the appliance, otherwise set to 'no'. 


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
_**None.  You cannot pipe objects to this Cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Version and current support access state.
 <p>
#### RELATED LINKS

* [Get-HPOVEulaStatus] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEulaStatus) 
* [Connect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Set-HPOVEulaStatus -Appliance appliance.contoso.com -supportAccess "yes"

</pre>
Connects to a specific appliance, accepting the EULA and enable Support Access.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Set-HPOVEulaStatus

#### SYNOPSIS

Accept the EULA and set support access for the specified appliance.

#### SYNTAX

<pre><code> Set-HPOVEulaStatus [-supportAccess] &lt;String&gt; [[-appliance] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Accept the EULA and set support access for the specified appliance.

#### PARAMETERS


`-supportAccess <String>`

	Set to 'yes' to allow HP suport access to the appliance, otherwise set to 'no'. 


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


`-appliance [<String>]`

	The hostname or IP address of the HP OneView appliance. If not specified, a connection must already be established with Connect-HPOVMgmt. 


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
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Version and current support access state.
 <p>
#### RELATED LINKS

* [Get-HPOVEulaStatus] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEulaStatus) 
* [Connect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Connect-HPOVMgmt appliance.contoso.com administrator MyPassw0rd
PS C:\> Set-HPOVEulaStatus -supportAccess "yes"


</pre>
Connects to a specific appliance, accepting the EULA and enable Support Access.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Set-HPOVEulaStatus

#### SYNOPSIS

Accept the EULA and set support access for the specified appliance.

#### SYNTAX

<pre><code> Set-HPOVEulaStatus [-supportAccess] &lt;String&gt; [[-appliance] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Accept the EULA and set support access for the specified appliance.

#### PARAMETERS


`-supportAccess <String>`

	Set to 'yes' to allow HP suport access to the appliance, otherwise set to 'no'. 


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


`-appliance [<String>]`

	The hostname or IP address of the HP OneView appliance. If not specified, a connection must already be established with Connect-HPOVMgmt. 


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
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Version and current support access state.
 <p>
#### RELATED LINKS

* [Get-HPOVEulaStatus] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEulaStatus) 
* [Connect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Connect-HPOVMgmt appliance.contoso.com administrator MyPassw0rd
PS C:\> Set-HPOVEulaStatus -supportAccess "yes"


</pre>
Connects to a specific appliance, accepting the EULA and enable Support Access.

            
            

***
<div align=right><a href="#Top">Top</a></div>



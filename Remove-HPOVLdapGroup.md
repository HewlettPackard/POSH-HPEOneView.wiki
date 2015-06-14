
<a name="top"></a>

#### <a href="#110">Library Version 1.10</a>
#### <a href="#120">Library Version 1.20</a>

<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Remove-HPOVLdapGroup

#### SYNOPSIS

Remove Directory Group.

#### SYNTAX

<pre><code>Remove-HPOVLdapGroup [-Group] &lt;Object&gt; [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Remove Directory Group(s) from the appliance. Can provide Group Name or Object for removal.

#### PARAMETERS

`-Group <Object>`

Aliases [-g] 

 Configured Directory Group Name. 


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

_System.Management.Automation.PSCustomObject_

    Single Group resource object. 
_System.Array_

    Collection of Group resource objects.

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

Removal Async task.


#### RELATED LINKS

* [Get-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLdapGroup) 
* [New-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLdapGroup) 
* [Get-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLdap) 
* [New-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLdap) 
* [Remove-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVLdap)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Remove-HPOVLdapGroup -Group "My Directory Group1"

</pre>
Remove "My Directroy Group1" from the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVLdapGroup | Remove-HPOVLdapGroup

</pre>
Get all groups and remove them from the appliance.

            
            
***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Remove-HPOVLdapGroup

#### SYNOPSIS

Remove Directory Group.

#### SYNTAX

<pre><code>Remove-HPOVLdapGroup [-Group] &lt;Object&gt; [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Remove Directory Group(s) from the appliance. Can provide Group Name or Object for removal.

#### PARAMETERS

`-Group <Object>`

Aliases [-g] 

 Configured Directory Group Name. 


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

_System.Management.Automation.PSCustomObject_

    Single Group resource object. 
_System.Array_

    Collection of Group resource objects.

#### OUTPUTS

_HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]_

Removal Async task.


#### RELATED LINKS

* [Get-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLdapGroup) 
* [New-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLdapGroup) 
* [Get-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLdap) 
* [New-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLdap) 
* [Remove-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVLdap)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Remove-HPOVLdapGroup -Group "My Directory Group1"

</pre>
Remove "My Directroy Group1" from the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVLdapGroup | Remove-HPOVLdapGroup

</pre>
Get all groups and remove them from the appliance.

            
            
***
<div align=right><a href="#Top">Top</a></div>



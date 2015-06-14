
<a name="top"></a>

#### <a href="#110">Library Version 1.10</a>
#### <a href="#120">Library Version 1.20</a>

<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Remove-HPOVSanManager

#### SYNOPSIS

Remove SAN Manager.

#### SYNTAX

<pre><code>Remove-HPOVSanManager [-SanManager] &lt;Object&gt; [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet is used to remove the specified SAN Manager from the appliance.

#### PARAMETERS

`-SanManager <Object>`

 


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

    Single SAN Manager resource object

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

Removal async task resource


#### RELATED LINKS

* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVSanManager) 
* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Add-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVSanManager) 
* [Update-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Update-HPOVSanManager)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Remove-HPOVSanManager bna.contoso.com

</pre>
Remove the bna.contoso.com SAN Manager from the appliance.

            
            
***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Remove-HPOVSanManager

#### SYNOPSIS

Remove SAN Manager.

#### SYNTAX

<pre><code>Remove-HPOVSanManager [-SanManager] &lt;Object&gt; [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet is used to remove the specified SAN Manager from the appliance.

#### PARAMETERS

`-SanManager <Object>`

 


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

    Single SAN Manager resource object

#### OUTPUTS

_Async Task to update SAN Manager [System.Management.Automation.PSCustomObject]_

Removal async task resource


#### RELATED LINKS

* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVSanManager) 
* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Add-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVSanManager) 
* [Update-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Update-HPOVSanManager)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Remove-HPOVSanManager bna.contoso.com

</pre>
Remove the bna.contoso.com SAN Manager from the appliance.

            
            
***
<div align=right><a href="#Top">Top</a></div>



<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Remove-HPOVLdap

#### SYNOPSIS

Remove authentication Directory.

#### SYNTAX
<pre><code>
Remove-HPOVLdap [-Directory] &lt;Object&gt; [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]
</code></pre>

#### DESCRIPTION
Remove authentication Directory from the appliance. Can provide Directory Name or Object for removal.

#### PARAMETERS
`-Directory <Object>`

Aliases ['d'] 

 Configured authentication Directory Name or Object. 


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

_System.Array_

    Collection of Directories 
_System.Management.Automation.PSCustomObject_

    Single Directory object

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

    Async removal task

    

#### RELATED LINKS

* [Get-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLdap) 
* [New-HPOVLdap] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLdap) 
* [Get-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLdapGroup) 
* [New-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLdapGroup) 
* [Remove-HPOVLdapGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVLdapGroup)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Remove-HPOVLdap -Directory "My Directory1"

</pre></code>
Remove "My Directroy Group1" from the appliance
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVLdap | Remove-HPOVLdap

</pre></code>
Get all Directories and remove them from the appliance

            
            
***
<div align=right><a href="#Top">Top</a></div>


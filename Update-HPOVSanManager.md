
<a name="top"></a>

#### <a href="#110">Library Version 1.10</a>
#### <a href="#120">Library Version 1.20</a>

<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Update-HPOVSanManager

#### SYNOPSIS

Refresh SAN Manager and it's configuration.

#### SYNTAX

<pre><code>Update-HPOVSanManager [-SANManager] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet is used to refresh a SAN Managers configuration.  You can provide the Name, URI or Object of a single or multiple SAN Managers.

#### PARAMETERS

`-SANManager <Object>`

Aliases [-Name] 

 Managed SAN Name, URI or Object to update. 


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

 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_System.Array_

    Multiple SAN Manager resources 
_System.Management.Automation.PSCustomObject_

    Single SAN Manager resource

#### OUTPUTS

_System.Array_

Single or Multiple Resources


#### RELATED LINKS

* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Add-HPOVSanManager) 
* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVSanManager)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Update-HPOVSanManager -name bna.contoso.com

</pre>
Refreshes the SAN Manager
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVSanManager | Update-HPOVSanManager

</pre>
Refreshes all SAN Managers on the appliance.

            
            
***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Update-HPOVSanManager

#### SYNOPSIS

Refresh SAN Manager and it's configuration.

#### SYNTAX

<pre><code>Update-HPOVSanManager [-SANManager] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet is used to refresh a SAN Managers configuration.  You can provide the Name, URI or Object of a single or multiple SAN Managers.

#### PARAMETERS

`-SANManager <Object>`

Aliases [-Name] 

 Managed SAN Name, URI or Object to update. 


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

 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_System.Array_

    Multiple Async Tasks to update SAN Managers 
_>HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]_

    Async Task to update SAN Manager

#### OUTPUTS

_System.Array_

Single or Multiple Resources


#### RELATED LINKS

* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Add-HPOVSanManager) 
* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVSanManager)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Update-HPOVSanManager -name bna.contoso.com

</pre>
Refreshes the SAN Manager
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVSanManager | Update-HPOVSanManager

</pre>
Refreshes all SAN Managers on the appliance.

            
            
***
<div align=right><a href="#Top">Top</a></div>



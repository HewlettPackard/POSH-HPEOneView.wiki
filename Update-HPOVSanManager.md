<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Update-HPOVSanManager

#### SYNOPSIS

Refresh SAN Manager and it's configuration.

#### SYNTAX
<pre><code>
Update-HPOVSanManager [-SANManager] &lt;Object&gt; [&lt;CommonParameters&gt;]
</code></pre>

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
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Update-HPOVSanManager -name bna.contoso.com

</pre></code>
Refreshes the SAN Manager
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVSanManager | Update-HPOVSanManager

</pre></code>
Refreshes all SAN Managers on the appliance.

            
            
***
<div align=right><a href="#Top">Top</a></div>


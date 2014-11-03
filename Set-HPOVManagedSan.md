<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Set-HPOVManagedSan

#### SYNOPSIS

Enable or Disable Automated SAN Zoning.

#### SYNTAX
<pre><code>
Set-HPOVManagedSan [-ManagedSan] &lt;Object&gt; [-DisableAutomatedZoning] &lt;SwitchParameter&gt; [&lt;CommonParameters&gt;]
</code></pre> <pre><code>
Set-HPOVManagedSan [-ManagedSan] &lt;Object&gt; [-EnableAutomatedZoning] &lt;SwitchParameter&gt; [&lt;CommonParameters&gt;]
</code></pre>

#### DESCRIPTION
This cmdlet is used to Enable or Disable a Managed SAN resource on the appliance.  Disabling a Managed SAN will prevent the appliance from configuring FC Zones.

#### PARAMETERS
`-ManagedSan <Object>`

Managed SAN Name, URI or Object. 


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

 `-EnableAutomatedZoning <SwitchParameter>`

Enable Automated Zoning for the specified Managed SAN. 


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

 `-DisableAutomatedZoning <SwitchParameter>`

Disable Automated Zoning for the specified Managed SAN. 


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

_System.Management.Automation.PSCustomObject_

        Single Resource 
_System.Array_

        Multiple Resources 
_System.String_

        Single resource Name or URI

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

        Single Resource

    
 
_System.Array_

        Multiple Resources

    

#### RELATED LINKS

* [Get-HPOVManagedSan] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVManagedSan) 
* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Add-HPOVSanManager) 
* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVSanManager) 
* [Update-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Update-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVSanManager)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Set-HPOVManagedSan Fabric_A -EnableAutomatedZoning

</pre></code>
Enable Automated SAN Zoning for 'Fabric_A'
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Set-HPOVManagedSan Fabric_A -DisableAutomatedZoning

</pre></code>
Disable Automated SAN Zoning for 'Fabric_A'
 
<pre><code>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVManagedSan | Set-HPOVManagedSan -EnableAutomatedZoning

</pre></code>
Enable Automated SAN Zoning for all managed SAN Fabrics

            
            
***
<div align=right><a href="#Top">Top</a></div>


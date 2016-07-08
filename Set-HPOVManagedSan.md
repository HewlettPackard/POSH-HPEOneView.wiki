<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Set-HPOVManagedSan

#### SYNOPSIS

Enable or Disable Automated SAN Zoning.

#### SYNTAX

<pre><code> Set-HPOVManagedSan [-Resource] &lt;Object&gt; [[-EnableAutomatedZoning] &lt;SwitchParameter&gt;] [[-ZoningPolicy] &lt;String&gt;] [[-EnableAliasing] &lt;SwitchParameter&gt;] [[-InitiatorNameFormat] &lt;String&gt;] [[-TargetGroupNameFormat] &lt;String&gt;] [[-TargetNameFormat] &lt;String&gt;] [[-ZoneNameFormat] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVManagedSan [-Resource] &lt;Object&gt; [[-EnableAutomatedZoning] &lt;SwitchParameter&gt;] [[-ZoningPolicy] &lt;String&gt;] [[-DisableAliasing] &lt;SwitchParameter&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVManagedSan [-Resource] &lt;Object&gt; [[-DisableAutomatedZoning] &lt;SwitchParameter&gt;] [[-ZoningPolicy] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet is used to Enable or Disable a Managed SAN resource on the appliance.  Disabling a Managed SAN will prevent the appliance from configuring FC Zones.

#### PARAMETERS


`-Resource <Object>`

	Aliases [-Fabric, -Name, -ManagedSan] 

  
 Managed SAN Name or Object. 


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


`-EnableAutomatedZoning [<SwitchParameter>]`

	Enable Automated Zoning for the specified Managed SAN.  When used, the default Zone Policy 'SingleInitiatorAllTargets' is set. 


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


`-DisableAutomatedZoning [<SwitchParameter>]`

	Disable Automated Zoning for the specified Managed SAN. 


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


`-ZoningPolicy [<String>]`

	Policy setting that affects the way that zones are created. Allowed values: 

  
 * SingleInitiatorAllTargets - Create one zone per initiator containing all targets connected to that initiator. 
 * SingleInitiatorSingleStorageSystem - Similar to SingleInitiatorAllTargets except that separate zones are created for targets that reside on different storage systems. 
 * SingleInitiatorSingleTarget - Create one zone per initiator/target pair. 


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


`-EnableAliasing [<SwitchParameter>]`

	Enable aliases to be created for initiators, targets and target groups based on the specified name formats 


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


`-DisableAliasing [<SwitchParameter>]`

	Disable aliases to be created for initiators, targets and target groups based on the specified name formats 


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


`-InitiatorNameFormat [<String>]`

	Format to use for initiator alias names. The following built-in variables can be used: {hostName}, {initiatorName}, {initiatorWwn}. 

  
 Example: "initiator_{hostname}_{initiatorName}" 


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


`-TargetGroupNameFormat [<String>]`

	Format to use for target group (ex. storage system port group) alias names. The following built-in variables can be used: {storageSystemName}, {targetGroupName}. 

  
 Example: "TargetGroup_{storageSystemName}_{targetGroupName}" 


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


`-TargetNameFormat [<String>]`

	Format to use for target (ex. storage system port) alias names. The following built-in variables can be used: {storageSystemName}, {targetName}. 

  
 Example: "Target_{storageSystemName}_{targetName}" 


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


`-ZoneNameFormat [<String>]`

	Format to use when naming new and updated zones. The following built-in variables can be used: {hostName}, {initiatorName}, {initiatorWwn}, {storageSystemName}, {targetName}, {targetGroupName}  

  
 Example: "{initiatorWwn}_{initiatorName}" 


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


`-ApplianceConnection [<Object>]`

	Aliases [-Appliance] 

  
 Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used. 
  
 Default Value: ${Global:ConnectSessions} | ? Default 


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
<td>(${Global:ConnectedSessions} | ? Default) </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByPropertyName)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**HPOneView.Storage.ManagedSan [System.Management.Automation.PSCustomObject]**_
 <p> Single Resource
 <p> _**System.Array <HPOneView.Storage.ManagedSan>**_
 <p> Multiple Resources
 <p>

#### OUTPUTS
_**HPOneView.Storage.ManagedSan [System.Management.Automation.PSCustomObject]**_
 <p> Single Updated Resource
 <p> _**System.Collections.ArrayList <HPOneView.Storage.ManagedSan>**_
 <p> Multiple Updated Resources
 <p>
#### RELATED LINKS

* [Get-HPOVManagedSan] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVManagedSan) 
* [Show-HPOVSanEndpoint] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVSanEndpoint) 
* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSanManager) 
* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager) 
* [Update-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Set-HPOVManagedSan Fabric_A -EnableAutomatedZoning -ApplianceConnection hpov.domain.com

</pre>
Enable Automated SAN Zoning for 'Fabric_A'
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVManagedSan Fabric_A -ApplianceConnection hpov.domain.com | Set-HPOVManagedSan -DisableAutomatedZoning

</pre>
Disable Automated SAN Zoning for 'Fabric_A'
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVManagedSan | Set-HPOVManagedSan -EnableAutomatedZoning -ZoningPolicy SingleInitiatorAllTargets

</pre>
Enable Automated SAN Zoning for all managed SAN Fabrics

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Set-HPOVManagedSan

#### SYNOPSIS

Enable or Disable Automated SAN Zoning.

#### SYNTAX

<pre><code> Set-HPOVManagedSan [-ManagedSan] &lt;Object&gt; [[-EnableAutomatedZoning] &lt;SwitchParameter&gt;] [[-ZoningPolicy] &lt;String&gt;] [[-EnableAliasing] &lt;SwitchParameter&gt;] [[-InitiatorNameFormat] &lt;String&gt;] [[-TargetGroupNameFormat] &lt;String&gt;] [[-TargetNameFormat] &lt;String&gt;] [[-ZoneNameFormat] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVManagedSan [-ManagedSan] &lt;Object&gt; [[-EnableAutomatedZoning] &lt;SwitchParameter&gt;] [[-ZoningPolicy] &lt;String&gt;] [[-DisableAliasing] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVManagedSan [-ManagedSan] &lt;Object&gt; [[-DisableAutomatedZoning] &lt;SwitchParameter&gt;] [[-ZoningPolicy] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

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


`-EnableAutomatedZoning [<SwitchParameter>]`

	(DEPRICATED - Please use -ZoningPolicy parameter.) Enable Automated Zoning for the specified Managed SAN.  When used, the default Zone Policy 'SingleInitiatorAllTargets' is set. 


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


`-DisableAutomatedZoning [<SwitchParameter>]`

	(DEPRICATED - Please use -ZoningPolicy parameter.) Disable Automated Zoning for the specified Managed SAN. 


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


`-ZoningPolicy [<String>]`

	Policy setting that affects the way that zones are created. Allowed values: 

  
 * NoZoning - Disable all automated zoning on the SAN and ignore policy settings related to zoning. 
 * SingleInitiatorAllTargets - Create one zone per initiator containing all targets connected to that initiator. 
 * SingleInitiatorSingleStorageSystem - Similar to SingleInitiatorAllTargets except that separate zones are created for targets that reside on different storage systems. 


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


`-EnableAliasing [<SwitchParameter>]`

	Enable aliases to be created for initiators, targets and target groups based on the specified name formats 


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


`-DisableAliasing [<SwitchParameter>]`

	Disable aliases to be created for initiators, targets and target groups based on the specified name formats 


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


`-InitiatorNameFormat [<String>]`

	Format to use for initiator alias names. The following built-in variables can be used: {hostName}, {initiatorName}, {initiatorWwn}. 

  
 Example: "initiator_{hostname}_{initiatorName}" 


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


`-TargetGroupNameFormat [<String>]`

	Format to use for target group (ex. storage system port group) alias names. The following built-in variables can be used: {storageSystemName}, {targetGroupName}. 

  
 Example: "TargetGroup_{storageSystemName}_{targetGroupName}" 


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


`-TargetNameFormat [<String>]`

	Format to use for target (ex. storage system port) alias names. The following built-in variables can be used: {storageSystemName}, {targetName}. 

  
 Example: "Target_{storageSystemName}_{targetName}" 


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


`-ZoneNameFormat [<String>]`

	Format to use when naming new and updated zones. The following built-in variables can be used: {hostName}, {initiatorName}, {initiatorWwn}, {storageSystemName}, {targetName}, {targetGroupName}  

  
 Example: "{initiatorWwn}_{initiatorName}" 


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
_**System.Management.Automation.PSCustomObject**_
 <p> Single Resource
 <p> _**System.Array**_
 <p> Multiple Resources
 <p> _**System.String**_
 <p> Single resource Name or URI
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Single Resource
 <p> _**System.Array**_
 <p> Multiple Resources
 <p>
#### RELATED LINKS

* [Get-HPOVManagedSan] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVManagedSan) 
* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSanManager) 
* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager) 
* [Update-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Set-HPOVManagedSan Fabric_A -ZoningPolicy SingleInitiatorAllTargets

</pre>
Enable Automated SAN Zoning for 'Fabric_A'
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Set-HPOVManagedSan Fabric_A -ZoningPolicy NoZoning

</pre>
Disable Automated SAN Zoning for 'Fabric_A'
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVManagedSan | Set-HPOVManagedSan -ZoningPolicy SingleInitiatorAllTargets

</pre>
Enable Automated SAN Zoning for all managed SAN Fabrics

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Set-HPOVManagedSan

#### SYNOPSIS

Enable or Disable Automated SAN Zoning.

#### SYNTAX

<pre><code> Set-HPOVManagedSan [-ManagedSan] &lt;Object&gt; [-DisableAutomatedZoning] &lt;SwitchParameter&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVManagedSan [-ManagedSan] &lt;Object&gt; [-EnableAutomatedZoning] &lt;SwitchParameter&gt;  [&lt;CommonParameters&gt;]</code></pre>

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
_**System.Management.Automation.PSCustomObject**_
 <p> Single Resource
 <p> _**System.Array**_
 <p> Multiple Resources
 <p> _**System.String**_
 <p> Single resource Name or URI
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Single Resource
 <p> _**System.Array**_
 <p> Multiple Resources
 <p>
#### RELATED LINKS

* [Get-HPOVManagedSan] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVManagedSan) 
* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSanManager) 
* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager) 
* [Update-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Set-HPOVManagedSan Fabric_A -EnableAutomatedZoning

</pre>
Enable Automated SAN Zoning for 'Fabric_A'
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Set-HPOVManagedSan Fabric_A -DisableAutomatedZoning

</pre>
Disable Automated SAN Zoning for 'Fabric_A'
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVManagedSan | Set-HPOVManagedSan -EnableAutomatedZoning

</pre>
Enable Automated SAN Zoning for all managed SAN Fabrics

            
            

***
<div align=right><a href="#Top">Top</a></div>



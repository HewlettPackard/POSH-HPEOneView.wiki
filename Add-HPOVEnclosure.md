<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Add-HPOVEnclosure

#### SYNOPSIS

Import an enclosure.

#### SYNTAX

<pre><code> Add-HPOVEnclosure [-Hostname] &lt;String&gt; [-EnclosureGroup] &lt;Object&gt; [-Username] &lt;String&gt; [-Password] &lt;String&gt; [-LicensingIntent] &lt;String&gt; [[-Baseline] &lt;Object&gt;] [[-ForceInstallFirmware] &lt;SwitchParameter&gt;] [[-ApplianceConnection] &lt;Object&gt;] [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Add-HPOVEnclosure [-Hostname] &lt;String&gt; [-Username] &lt;String&gt; [-Password] &lt;String&gt; [-Monitored] &lt;SwitchParameter&gt; [[-ApplianceConnection] &lt;Object&gt;] [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will import an enclosure for HPE OneView management.  The Onboard Administrator needs to have at least an IP Address for each OA module, and a valid Administrator account.  An Enclosure Group must also be created.
	
Add-HPOVEnclosure will attempt a connection to the XML Reply interface to examine if an existing VC Domain is present.  If so, you are prompted if you wish to continue and force import the enclosure.  FORCE IMPORT OF AN ENCLOSURE WILL DELETE ANY EXISTING VC DOMAIN CONFIGURATION, AND NOT PERFORM ANY VC DOMAIN CONFIGURATION MIGRATION.  PLEASE BACKUP YOUR VC DOMAIN IF YOU WISH TO RESTORE TO ITS ORIGINAL CONFIGURATION.

#### PARAMETERS


`-Hostname <String>`

	Aliases [-oa] 

  
 IP Address, Hostname or FQDN of the Primary C7000 Onboard Administrator (OA). 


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


`-EnclosureGroup <Object>`

	Aliases [-eg, -enclGroupName] 

  
 Enclosure Group Name to associate with the enclosure to import. 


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


`-Username <String>`

	Aliases [-u, -user] 

  
 Administrator account of the target OA.  Can be either an OA Local Administrator or Active Directory (AD) account if the OA is configured for AD authentication. 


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
<td>3</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Password <String>`

	Aliases [-p, -pw] 

  
 Administrator Account password of the OA specified. 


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
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-LicensingIntent <String>`

	Aliases [-license, -l] 

  
 Specifies whether the intent is to apply either OneView or OneView w/o iLO licenses to the servers in the enclosure being imported. 
  
 Accepted values are 
  
 * OneView 
 * OneViewNoiLO 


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
<td>5</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Baseline [<Object>]`

	Aliases [-fwIso, -fwBaselineIsoFilename] 

  
 Baseline File Name, Name, URI or Object. 
  
 Examples: 
  
 $FileName = "bp-hp-service-pack-for-proliant-oneview-2014-11-30-05.iso" 
 $Name = "HP Service Pack For ProLiant  OneView 2014 11 13" 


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
<td>6</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ForceInstallFirmware [<SwitchParameter>]`

	Aliases [-forceFw, -forceInstall] 

  
  Force the installation of the provided Firmware Baseline. 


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


`-Monitored <SwitchParameter>`

	Add the specified enclosure for monitor only management.  You can view hardware for inventory and status information only.  Omitting this parameter, you can apply configurations, deploy server profiles, monitor operation status, collect statistics, and alert users to specific conditions. 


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


`-ApplianceConnection [<Object>]`

	Aliases [-Appliance] 

  
 Specify one HPOneView.Appliance.Connection object or Name property value. 
  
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
<td>false</td></tr>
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

	When attempting to add a Server to the appliance, the appliance will validate the target Server is not already claimed.  If it is, this parameter is used when the server has been claimed by another appliance to bypass the confirmation prompt, and force add the server resource. 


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
_**None.  You cannot pipe objects to this Cmdlet.**_
 <p> <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async task Resource object for monitoring the enclosure import process.
 <p>
#### RELATED LINKS

* [Get-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosure) 
* [Get-HPOVLogicalEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalEnclosure) 
* [Update-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVEnclosure) 
* [Update-HPOVLogicalEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVLogicalEnclosure) 
* [Remove-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVEnclosure) 
* [Invoke-HPOVcmMigration] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Invoke-HPOVcmMigration) 
* [New-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVEnclosureGroup) 
* [Get-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosureGroup) 
* [Get-HPOVBaseline] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVBaseline) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Add-HPOVEnclosure -oa "192.168.1.1" -enclGroupName EG1 -user admin -pass hpinvent -license OneView

</pre>
Add a new enclosure to the appliance, using the EG1 Enclosure Group.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Add-HPOVEnclosure -oa "192.168.1.1" -enclGroupName EG1 -user admin -pass hpinvent -license OneView -confirm:$false
Add a new enclosure to the appliance, using the EG1 Enclosure Group, and force add the target enclosure.

</pre>
THIS IS A DISTRUCTIVE PROCESS IF AN EXISTING VC DOMAIN EXISTS.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Add-HPOVEnclosure -oa "192.168.1.1" -user admin -pass hpinvent -monitored

</pre>
Add a new enclosure to the appliance for monitoring only.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Add-HPOVEnclosure

#### SYNOPSIS

Import an enclosure.

#### SYNTAX

<pre><code> Add-HPOVEnclosure [-hostname] &lt;String&gt; [-enclGroupName] &lt;String&gt; [-username] &lt;String&gt; [-password] &lt;String&gt; [-licensingIntent] &lt;String&gt; [[-baseline] &lt;Object&gt;] [[-forceInstallFirmware] &lt;SwitchParameter&gt;] [[-Force] &lt;SwitchParameter&gt;] [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Add-HPOVEnclosure [-hostname] &lt;String&gt; [-username] &lt;String&gt; [-password] &lt;String&gt; [-Monitored] &lt;SwitchParameter&gt; [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will import an enclosure for HP OneView management.  The Onboard Administrator needs to have at least an IP Address for each OA module, and a valid Administrator account.  An Enclosure Group must also be created.
	
Add-HPOVEnclosure will attempt a connection to the XML Reply interface to examine if an existing VC Domain is present.  If so, you are prompted if you wish to continue and force import the enclosure.  FORCE IMPORT OF AN ENCLOSURE WILL DELETE ANY EXISTING VC DOMAIN CONFIGURATION, AND NOT PERFORM ANY VC DOMAIN CONFIGURATION MIGRATION.  PLEASE BACKUP YOUR VC DOMAIN IF YOU WISH TO RESTORE TO ITS ORIGINAL CONFIGURATION.

#### PARAMETERS


`-hostname <String>`

	Aliases [-oa] 

 REQUIRED. IP Address, Hostname or FQDN of the Primary C7000 Onboard Administrator (OA). 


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


`-enclGroupName <String>`

	Aliases [-eg] 

 REQUIRED. Enclosure Group Name to associate with the enclosure to import. 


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


`-username <String>`

	Aliases [-u, -user] 

 REQUIRED. Administrator account of the target OA.  Can be either an OA Local Administrator or Active Directory (AD) account if the OA is configured for AD authentication. 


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
<td>3</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-password <String>`

	Aliases [-p, -pw] 

 REQUIRED. Administrator Account password of the OA specified. 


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
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-licensingIntent <String>`

	Aliases [-license, -l] 

 REQUIRED. Specifies whether the intent is to apply either OneView or OneView w/o iLO licenses to the servers in the enclosure being imported. 
  
 Accepted values are 
  
 * OneView 
 * OneViewNoiLO 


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
<td>5</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-baseline [<Object>]`

	Aliases [-fwIso, -fwBaselineIsoFilename] 

 OPTIONAL. Baseline File Name, Name, URI or Object. 
  
 Examples: 
  
 $FileName = "bp-hp-service-pack-for-proliant-oneview-2014-11-30-05.iso" 
 $Name = "HP Service Pack For ProLiant  OneView 2014 11 13" 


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
<td>6</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-forceInstallFirmware [<SwitchParameter>]`

	Aliases [-forceFw, -forceInstall] 

 OPTIONAL.  Force the installation of the provided Firmware Baseline. 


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


`-Monitored <SwitchParameter>`

	OPTIONAL.  Add the specified enclosure for monitor only management.  You can view hardware for inventory and status information only.  Omitting this parameter, you can apply configurations, deploy server profiles, monitor operation status, collect statistics, and alert users to specific conditions. 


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


`-Force [<SwitchParameter>]`

	[DEPRECATE PARAMETER]  Please use the standard -Confirm:$false PowerShell Parameter to force import an enclosure and bypass the confirmation prompt. 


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

	When attempting to add a Server to the appliance, the appliance will validate the target Server is not already claimed.  If it is, this parameter is used when the server has been claimed by another appliance to bypass the confirmation prompt, and force add the server resource. 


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
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async task Resource object for monitoring the enclosure import process.
 <p>
#### RELATED LINKS

* [Get-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosure) 
* [Update-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVEnclosure) 
* [Remove-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVEnclosure) 
* [Invoke-HPOVcmMigration] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Invoke-HPOVcmMigration) 
* [New-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVEnclosureGroup) 
* [Get-hpovSppFile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-hpovSppFile) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Add-HPOVEnclosure -oa "192.168.1.1" -enclGroupName EG1 -user admin -pass hpinvent -license OneView

</pre>
Add a new enclosure to the appliance, using the EG1 Enclosure Group.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Add-HPOVEnclosure -oa "192.168.1.1" -enclGroupName EG1 -user admin -pass hpinvent -license OneView -confirm:$false
Add a new enclosure to the appliance, using the EG1 Enclosure Group, and force add the target enclosure.

</pre>
THIS IS A DISTRUCTIVE PROCESS IF AN EXISTING VC DOMAIN EXISTS.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Add-HPOVEnclosure -oa "192.168.1.1" -user admin -pass hpinvent -monitored

</pre>
Add a new enclosure to the appliance for monitoring only.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Add-HPOVEnclosure

#### SYNOPSIS

Import an enclosure.

#### SYNTAX

<pre><code> Add-HPOVEnclosure [-hostname] &lt;String&gt; [-enclGroupName] &lt;String&gt; [-username] &lt;String&gt; [-password] &lt;String&gt; [-licensingIntent] &lt;String&gt; [[-fwBaselineIsoFilename] &lt;String&gt;] [[-Force] &lt;SwitchParameter&gt;] [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will import an enclosure for HP OneView management.  The Onboard Administrator needs to have at least an IP Address for each OA module, and a valid Administrator account.  An Enclosure Group must also be created.
	
Add-HPOVEnclosure will attempt a connection to the XML Reply interface to examine if an existing VC Domain is present.  If so, you are prompted if you wish to continue and force import the enclosure.

FORCE IMPORT OF AN ENCLOSURE WILL DELETE ANY EXISTING VC DOMAIN CONFIGURATION, AND NOT PERFORM ANY VC DOMAIN CONFIGURATION MIGRATION.  PLEASE BACKUP YOUR VC DOMAIN IF YOU WISH TO RESTORE TO ITS ORIGINAL CONFIGURATION.

#### PARAMETERS


`-hostname <String>`

	Aliases [-oa] 

 REQUIRED. Administrator account of the target OA. 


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


`-enclGroupName <String>`

	Aliases [-eg] 

 REQUIRED. Enclosure Group Name to associate with the enclosure to import. 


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


`-username <String>`

	Aliases [-u, -user] 

 REQUIRED. Administrator account of the target OA. 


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
<td>3</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-password <String>`

	Aliases [-p, -pw] 

 REQUIRED. Account password of the OA specified. 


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
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-licensingIntent <String>`

	Aliases [-license, -l] 

 REQUIRED. Specifies whether the intent is to apply either OneView or OneView w/o iLO licenses to the servers in the enclosure being imported. 
  
 Accepted values are 
  
 * OneView 
 * OneViewNoiLO 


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
<td>5</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-fwBaselineIsoFilename [<String>]`

	Aliases [-fwIso] 

 OPTIONAL. SPP Baseline file name. e.g. SPP2013090_2013_0830_30.iso 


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
<td>6</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Force [<SwitchParameter>]`

	 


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
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Async task Resource object for monitoring the enclosure import process.
 <p>
#### RELATED LINKS

* [Get-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosure) 
* [New-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVEnclosureGroup) 
* [Get-hpovSppFile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-hpovSppFile) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Add-HPOVEnclosure -oa "192.168.1.1" -enclGroupName EG1 -user admin -pass hpinvent -license OneView

</pre>
Add a new enclosure to the appliance, using the EG1 Enclosure Group.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Add-HPOVEnclosure -oa "192.168.1.1" -enclGroupName EG1 -user admin -pass hpinvent -license OneView -confirm:$false
Add a new enclosure to the appliance, using the EG1 Enclosure Group, and force add the target enclosure.


</pre>
THIS IS A DISTRUCTIVE PROCESS IF A VIRTUAL CONNECT DOMAIN EXISTS.

            
            

***
<div align=right><a href="#Top">Top</a></div>



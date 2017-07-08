<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Invoke-HPOVVcmMigration
<p>
Migrate Virtual Connect Manager to HP OneView.

### SYNTAX
<p>
<pre><code>Invoke-HPOVVcmMigration [-OAIPAddress] &lt;String&gt; [-OAUserName] &lt;String&gt; [-OAPassword] &lt;String&gt; [-VCMUserName] &lt;String&gt; [-VCMPassword] &lt;String&gt; [-LicensingIntent] &lt;String&gt; [-EnclosureGroup] &lt;Object&gt; [-LogicalInterconnectGroup] &lt;Object&gt;[ [-Async] &lt;SwitchParameter&gt;] [-ApplianceConnection] &lt;Object&gt;[ [-WhatIf] &lt;SwitchParameter&gt;][ [-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Invoke-HPOVVcmMigration [-OAIPAddress] &lt;String&gt; [-OAUserName] &lt;String&gt; [-OAPassword] &lt;String&gt; [-VCMUserName] &lt;String&gt; [-VCMPassword] &lt;String&gt; [-LicensingIntent] &lt;String&gt; [-VCEMCMS] &lt;String&gt; [-VCEMUser] &lt;String&gt; [-VCEMPassword] &lt;String&gt; [-EnclosureGroup] &lt;Object&gt; [-LogicalInterconnectGroup] &lt;Object&gt; [-ApplianceConnection] &lt;Object&gt;[ [-WhatIf] &lt;SwitchParameter&gt;][ [-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Invoke-HPOVVcmMigration [-OAIPAddress] &lt;String&gt; [-OAUserName] &lt;String&gt; [-OAPassword] &lt;String&gt; [-VCMUserName] &lt;String&gt; [-VCMPassword] &lt;String&gt; [-LicensingIntent] &lt;String&gt;[ [-Report] &lt;SwitchParameter&gt;] [-EnclosureGroup] &lt;Object&gt; [-LogicalInterconnectGroup] &lt;Object&gt; [-Export] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt;[ [-WhatIf] &lt;SwitchParameter&gt;][ [-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This function is used to migrate an existing Virtual Connect Manager configuration to HP OneView.  If an enclosure was added to an HP OneView appliance as Monitor-Only, then you must first remove the enclosure from the appliance, and then use this cmdlet to migrate the enclosure.
    
Using the -VCEMCMS, -VCEMUser and -VCEMPassword parameters, the targeted Virtual Connect Domain can be removed from a Virual Connect Enterprise Manager Domain Group first before initiating the VC Migration tool within the HP OneView appliance.
    
The required VCEM 7.3/7.4 Patch is available here:  ftp://ftp.hp.com/pub/softlib2/software1/pubsw-generic/p270829882/v106568.
    
VCEM 7.4.1 or greater users do not require the patch to be installed, as the API is built into 7.4.1 or greater.
    
It is important to also have a Virtual Connect Domain Backup prior to migration.  You may also want to gather the output from the 'show config -includepoolinfo' VCM CLI command to review or verify resources were migrated successfully.
    
Please read 'Chapter 9 Planning for enclosure migration from VCM into HP OneView' in the HP OneView 1.20 User Guide for more information about migration and other planning resources.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Async &lt;SwitchParameter&gt;<p>
Use this parameter to immediately return the async task.  By default, the Cmdlet will wait for the task to complete.

<table><tbody><tr><td>Aliases</td><td>NoWait</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Confirm &lt;SwitchParameter&gt;<p>


<table><tbody><tr><td>Aliases</td><td>cf</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -EnclosureGroup &lt;Object&gt;<p>
Aliases [-eg]
OPTIONAL. The Name, URI or Object of an existing Enclosure Group.  If the Enclosure Group Name does not exist, a new resource with the String value provided will be created.  If omitted, a new Enclosure Group will be created based on the Serial Number of the Enclosure (Example: 'EG_USE1234567A').

<table><tbody><tr><td>Aliases</td><td>eg</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue, ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Export &lt;String&gt;<p>
REQUIRED if the -report switch is provided.  The directory path in which to save the report output to a file.

	* Filename will be created in the format: [path]\{enclsoureName}_{date}.report

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -LicensingIntent &lt;String&gt;<p>
Aliases [-license, -l]
REQUIRED. Specifies whether the intent is to apply either OneView or OneView w/o iLO licenses to the servers in the enclosure being imported.

Accepted values are
                    
	* OneView
	* OneViewNoiLO

<table><tbody><tr><td>Aliases</td><td>license, l</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -LogicalInterconnectGroup &lt;Object&gt;<p>
Aliases [-lig]
OPTIONAL. The Name, URI or Object of an existing Logical Interconnect Group.  If the Logical Interconnect Group Name does not exist, a new resource with the String value provided will be created.  If omitted, a new Logical Interconnect Group will be created based on the Serial Number of the Enclosure (Example: 'LIG_USE1234567A').

<table><tbody><tr><td>Aliases</td><td>lig</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue, ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -OAIPAddress &lt;String&gt;<p>
Aliases [-oaip]
REQUIRED. IP address or FQDN of the Primary Onboard Administrator in the target enclosure.

<table><tbody><tr><td>Aliases</td><td>oip</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -OAPassword &lt;String&gt;<p>
Aliases [-op]
REQUIRED. Password for the Administrator account of the target OA.

<table><tbody><tr><td>Aliases</td><td>op</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -OAUserName &lt;String&gt;<p>
Aliases [-ou]
REQUIRED. Administrator account of the target OA.

<table><tbody><tr><td>Aliases</td><td>ou</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Report &lt;SwitchParameter&gt;<p>
OPTIONAL. Execute the migration report only. Do not execute the migration process.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VCEMCMS &lt;String&gt;<p>
The IP Address or FQDN of the VCEM host.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VCEMPassword &lt;String&gt;<p>
Administrator level account password on the VCEM host.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VCEMUser &lt;String&gt;<p>
Administrator level account name available on the VCEM host.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VCMPassword &lt;String&gt;<p>
Aliases [-vp]
REQUIRED. Password for the Administrator account of Virtual Connect Manager.

<table><tbody><tr><td>Aliases</td><td>vp</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VCMUserName &lt;String&gt;<p>
Aliases [-vu]

<table><tbody><tr><td>Aliases</td><td>vu</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -WhatIf &lt;SwitchParameter&gt;<p>


<table><tbody><tr><td>Aliases</td><td>wi</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Management.Automation.PSCustomObject**_
 Valid Enclosure Group resource the appliance will migrate the source enclosure into


### Return Values

_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 
Async task Resource object for monitoring the enclosure import process


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> $task = Remove-HPOVServerProfile -profile "Profile6"
PS C:\> Wait-HPOVTaskComplete $task.uri
                        
</pre>
Remove the profile specifed by name. Wait for remove to complete.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> $profile = Get-HPOVServerProfile -name "Profile2"
PS C:\> Remove-HPOVServerProfile $profile -confirm:$false
</pre>
Remove the profile specifed by $profile. Disable confirmation prompt.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> Get-HPOVServerProfile | Remove-HPOVServerProfile
Search for all profiles and remove them from appliance.PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator -VCMPassword hpinvent -licensingIntent OneView
</pre>
Migration will occur and create a new Enclosure Group and new Logical Interconnect Group based on the enclosure serial number.


 <pre> -------------------------- EXAMPLE 4 --------------------------<p>
PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator -VCMPassword hpinvent -eg "EnclosureGroup1" -licensingIntent OneView
</pre>
Migration will occur and import the target enclosure into an existing Enclosure Group named "EnclosureGroup1"


 <pre> -------------------------- EXAMPLE 5 --------------------------<p>
PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator -VCMPassword hpinvent -licensingIntent OneView -report -export "c:\VCM-MigrationReports"
The migration report will be executed and the result saved to the file "c:\VCM-MigrationReports\{enclosureName}_{date}.report". 
</pre>
Migration will not be attempted.


 <pre> -------------------------- EXAMPLE 6 --------------------------<p>
PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator -VCMPassword hpinvent -licensingIntent OneView -VCEMCMS vcemcms.contoso.com -VCEMUser Domain\Adminisrator -VCEMPassword MyPassword
</pre>
Perform a migration of a VCEM managed enclosure to HP OneView.



### Related Links

* [Get-HPOVEnclosure](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosure)
* [Add-HPOVEnclosure](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVEnclosure)
* [Update-HPOVEnclosure](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVEnclosure)
* [Remove-HPOVEnclosure](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVEnclosure)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## Invoke-HPOVVcmMigration
<p>
Migrate Virtual Connect Manager to HP OneView.

### SYNTAX
<p>
<pre><code>Invoke-HPOVVcmMigration [-OAIPAddress] &lt;String&gt; [-OAUserName] &lt;String&gt; [-OAPassword] &lt;String&gt; [-VCMUserName] &lt;String&gt; [-VCMPassword] &lt;String&gt; [-LicensingIntent] &lt;String&gt; [-EnclosureGroup] &lt;Object&gt; [-LogicalInterconnectGroup] &lt;Object&gt;[ [-Async] &lt;SwitchParameter&gt;] [-ApplianceConnection] &lt;Object&gt;[ [-WhatIf] &lt;SwitchParameter&gt;][ [-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Invoke-HPOVVcmMigration [-OAIPAddress] &lt;String&gt; [-OAUserName] &lt;String&gt; [-OAPassword] &lt;String&gt; [-VCMUserName] &lt;String&gt; [-VCMPassword] &lt;String&gt; [-LicensingIntent] &lt;String&gt; [-VCEMCMS] &lt;String&gt; [-VCEMUser] &lt;String&gt; [-VCEMPassword] &lt;String&gt; [-EnclosureGroup] &lt;Object&gt; [-LogicalInterconnectGroup] &lt;Object&gt; [-ApplianceConnection] &lt;Object&gt;[ [-WhatIf] &lt;SwitchParameter&gt;][ [-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Invoke-HPOVVcmMigration [-OAIPAddress] &lt;String&gt; [-OAUserName] &lt;String&gt; [-OAPassword] &lt;String&gt; [-VCMUserName] &lt;String&gt; [-VCMPassword] &lt;String&gt; [-LicensingIntent] &lt;String&gt;[ [-Report] &lt;SwitchParameter&gt;] [-EnclosureGroup] &lt;Object&gt; [-LogicalInterconnectGroup] &lt;Object&gt; [-Export] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt;[ [-WhatIf] &lt;SwitchParameter&gt;][ [-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This function is used to migrate an existing Virtual Connect Manager configuration to HP OneView.  If an enclosure was added to an HP OneView appliance as Monitor-Only, then you must first remove the enclosure from the appliance, and then use this cmdlet to migrate the enclosure.
    
Using the -VCEMCMS, -VCEMUser and -VCEMPassword parameters, the targeted Virtual Connect Domain can be removed from a Virual Connect Enterprise Manager Domain Group first before initiating the VC Migration tool within the HP OneView appliance.
    
The required VCEM 7.3/7.4 Patch is available here:  ftp://ftp.hp.com/pub/softlib2/software1/pubsw-generic/p270829882/v106568.
    
VCEM 7.4.1 or greater users do not require the patch to be installed, as the API is built into 7.4.1 or greater.
    
It is important to also have a Virtual Connect Domain Backup prior to migration.  You may also want to gather the output from the 'show config -includepoolinfo' VCM CLI command to review or verify resources were migrated successfully.
    
Please read 'Chapter 9 Planning for enclosure migration from VCM into HP OneView' in the HP OneView 1.20 User Guide for more information about migration and other planning resources.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Async &lt;SwitchParameter&gt;<p>
Use this parameter to immediately return the async task.  By default, the Cmdlet will wait for the task to complete.

<table><tbody><tr><td>Aliases</td><td>NoWait</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Confirm &lt;SwitchParameter&gt;<p>


<table><tbody><tr><td>Aliases</td><td>cf</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -EnclosureGroup &lt;Object&gt;<p>
Aliases [-eg]
OPTIONAL. The Name, URI or Object of an existing Enclosure Group.  If the Enclosure Group Name does not exist, a new resource with the String value provided will be created.  If omitted, a new Enclosure Group will be created based on the Serial Number of the Enclosure (Example: 'EG_USE1234567A').

<table><tbody><tr><td>Aliases</td><td>eg</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue, ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Export &lt;String&gt;<p>
REQUIRED if the -report switch is provided.  The directory path in which to save the report output to a file.
        
* Filename will be created in the format: [path]\{enclsoureName}_{date}.report

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -LicensingIntent &lt;String&gt;<p>
Aliases [-license, -l]
REQUIRED. Specifies whether the intent is to apply either OneView or OneView w/o iLO licenses to the servers in the enclosure being imported.
                
Accepted values are
                    
* OneView
* OneViewNoiLO

<table><tbody><tr><td>Aliases</td><td>license, l</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -LogicalInterconnectGroup &lt;Object&gt;<p>
Aliases [-lig]
OPTIONAL. The Name, URI or Object of an existing Logical Interconnect Group.  If the Logical Interconnect Group Name does not exist, a new resource with the String value provided will be created.  If omitted, a new Logical Interconnect Group will be created based on the Serial Number of the Enclosure (Example: 'LIG_USE1234567A').

<table><tbody><tr><td>Aliases</td><td>lig</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue, ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -OAIPAddress &lt;String&gt;<p>
Aliases [-oaip]
REQUIRED. IP address or FQDN of the Primary Onboard Administrator in the target enclosure.

<table><tbody><tr><td>Aliases</td><td>oip</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -OAPassword &lt;String&gt;<p>
Aliases [-op]
REQUIRED. Password for the Administrator account of the target OA.

<table><tbody><tr><td>Aliases</td><td>op</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -OAUserName &lt;String&gt;<p>
Aliases [-ou]
REQUIRED. Administrator account of the target OA.

<table><tbody><tr><td>Aliases</td><td>ou</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Report &lt;SwitchParameter&gt;<p>
OPTIONAL. Execute the migration report only. Do not execute the migration process.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VCEMCMS &lt;String&gt;<p>
The IP Address or FQDN of the VCEM host.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VCEMPassword &lt;String&gt;<p>
Administrator level account password on the VCEM host.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VCEMUser &lt;String&gt;<p>
Administrator level account name available on the VCEM host.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VCMPassword &lt;String&gt;<p>
Aliases [-vp]
REQUIRED. Password for the Administrator account of Virtual Connect Manager.

<table><tbody><tr><td>Aliases</td><td>vp</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VCMUserName &lt;String&gt;<p>
Aliases [-vu]

<table><tbody><tr><td>Aliases</td><td>vu</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -WhatIf &lt;SwitchParameter&gt;<p>


<table><tbody><tr><td>Aliases</td><td>wi</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Management.Automation.PSCustomObject**_
 Valid Enclosure Group resource the appliance will migrate the source enclosure into


### Return Values

_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 
Async task Resource object for monitoring the enclosure import process


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> $task = Remove-HPOVServerProfile -profile "Profile6"
PS C:\> Wait-HPOVTaskComplete $task.uri
                        
</pre>
Remove the profile specifed by name. Wait for remove to complete.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> $profile = Get-HPOVServerProfile -name "Profile2"
PS C:\> Remove-HPOVServerProfile $profile -confirm:$false
</pre>
Remove the profile specifed by $profile. Disable confirmation prompt.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> Get-HPOVServerProfile | Remove-HPOVServerProfile
Search for all profiles and remove them from appliance.PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator -VCMPassword hpinvent -licensingIntent OneView
</pre>
Migration will occur and create a new Enclosure Group and new Logical Interconnect Group based on the enclosure serial number.


 <pre> -------------------------- EXAMPLE 4 --------------------------<p>
PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator -VCMPassword hpinvent -eg "EnclosureGroup1" -licensingIntent OneView
</pre>
Migration will occur and import the target enclosure into an existing Enclosure Group named "EnclosureGroup1"


 <pre> -------------------------- EXAMPLE 5 --------------------------<p>
PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator -VCMPassword hpinvent -licensingIntent OneView -report -export "c:\VCM-MigrationReports"
The migration report will be executed and the result saved to the file "c:\VCM-MigrationReports\{enclosureName}_{date}.report". 
</pre>
Migration will not be attempted.


 <pre> -------------------------- EXAMPLE 6 --------------------------<p>
PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator -VCMPassword hpinvent -licensingIntent OneView -VCEMCMS vcemcms.contoso.com -VCEMUser Domain\Adminisrator -VCEMPassword MyPassword
</pre>
Perform a migration of a VCEM managed enclosure to HP OneView.



### Related Links

* [Get-HPOVEnclosure](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosure)
* [Add-HPOVEnclosure](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVEnclosure)
* [Update-HPOVEnclosure](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVEnclosure)
* [Remove-HPOVEnclosure](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVEnclosure)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## Invoke-HPOVVcmMigration
<p>
Migrate Virtual Connect Manager to HP OneView.

### SYNTAX
<p>
<pre><code>Invoke-HPOVVcmMigration [-OAIPAddress] &lt;String&gt; [-OAUserName] &lt;String&gt; [-OAPassword] &lt;String&gt; [-VCMUserName] &lt;String&gt; [-VCMPassword] &lt;String&gt; [-EnclosureGroup] &lt;Object&gt; [-LogicalInterconnectGroup] &lt;Object&gt; [-LicensingIntent] &lt;String&gt;[ [-Async] &lt;SwitchParameter&gt;] [-ApplianceConnection] &lt;Object&gt;[ [-WhatIf] &lt;SwitchParameter&gt;][ [-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Invoke-HPOVVcmMigration [-OAIPAddress] &lt;String&gt; [-OAUserName] &lt;String&gt; [-OAPassword] &lt;String&gt; [-VCMUserName] &lt;String&gt; [-VCMPassword] &lt;String&gt; [-EnclosureGroup] &lt;Object&gt; [-LogicalInterconnectGroup] &lt;Object&gt; [-LicensingIntent] &lt;String&gt; [-VCEMCMS] &lt;String&gt; [-VCEMUser] &lt;String&gt; [-VCEMPassword] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt;[ [-WhatIf] &lt;SwitchParameter&gt;][ [-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Invoke-HPOVVcmMigration [-OAIPAddress] &lt;String&gt; [-OAUserName] &lt;String&gt; [-OAPassword] &lt;String&gt; [-VCMUserName] &lt;String&gt; [-VCMPassword] &lt;String&gt; [-EnclosureGroup] &lt;Object&gt; [-LogicalInterconnectGroup] &lt;Object&gt; [-LicensingIntent] &lt;String&gt;[ [-Report] &lt;SwitchParameter&gt;] [-Export] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt;[ [-WhatIf] &lt;SwitchParameter&gt;][ [-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This function is used to migrate an existing Virtual Connect Manager configuration to HP OneView.  If an enclosure was added to an 
HP OneView appliance as Monitor-Only, then you must first remove the enclosure from the appliance, and then use this Cmdlet to 
migrate the enclosure.
    
Using the -VCEMCMS, -VCEMUser and -VCEMPassword parameters, the targeted Virtual Connect Domain can be removed from a Virual Connect 
Enterprise Manager Domain Group first before initiating the VC Migration tool within the HP OneView appliance.
    
The required VCEM 7.3/7.4 Patch is available here:  ftp://ftp.hp.com/pub/softlib2/software1/pubsw-generic/p270829882/v106568.
    
VCEM 7.4.1 or greater users do not require the patch to be installed, as the API is built into 7.4.1 or greater.
    
It is important to also have a Virtual Connect Domain Backup prior to migration.  You may also want to gather the output from the 
'show config -includepoolinfo' VCM CLI command to review or verify resources were migrated successfully.
    
Please read 'Chapter 9 Planning for enclosure migration from VCM into HP OneView' in the HP OneView 1.20 User Guide for more 
information about migration and other planning resources.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-appliance]
The name of the appliance or list of appliances to execute the command against.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Async &lt;SwitchParameter&gt;<p>
Aliases [-NoWait]
OPTIONAL. Do not wait on the migration task to complete. If omitted, the Cmdlet will monitor the task to completion before returning control to the caller.

<table><tbody><tr><td>Aliases</td><td>NoWait</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Confirm &lt;SwitchParameter&gt;<p>


<table><tbody><tr><td>Aliases</td><td>cf</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -EnclosureGroup &lt;Object&gt;<p>
Aliases [-eg]
OPTIONAL. The Name, URI or Object of an existing Enclosure Group.  If the Enclosure Group Name does not exist, a new resource with the String value provided will be created.  If omitted, a new Enclosure Group will be created based on the Serial Number of the Enclosure (Example: 'EG_USE1234567A').

<table><tbody><tr><td>Aliases</td><td>eg</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>5</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue, ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Export &lt;String&gt;<p>
REQUIRED if the -report switch is provided.  The directory path in which to save the report output to a file.
        
* Filename will be created in the format: [path]\{enclsoureName}_{date}.report

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -LicensingIntent &lt;String&gt;<p>
Aliases [-license, -l]
REQUIRED. Specifies whether the intent is to apply either OneView or OneView w/o iLO licenses to the servers in the enclosure 
being imported.
                
Accepted values are
                    
* OneView
* OneViewNoiLO

<table><tbody><tr><td>Aliases</td><td>license, l</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>7</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -LogicalInterconnectGroup &lt;Object&gt;<p>
Aliases [-lig]
OPTIONAL. The Name, URI or Object of an existing Logical Interconnect Group.  If the Logical Interconnect Group Name does not exist, a new resource with the String value provided will be created.  If omitted, a new Logical Interconnect Group will be created based on the Serial Number of the Enclosure (Example: 'LIG_USE1234567A').

<table><tbody><tr><td>Aliases</td><td>lig</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>6</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue, ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -OAIPAddress &lt;String&gt;<p>
Aliases [-oaip]
REQUIRED. IP address or FQDN of the Primary Onboard Administrator in the target enclosure.

<table><tbody><tr><td>Aliases</td><td>oip</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -OAPassword &lt;String&gt;<p>
Aliases [-op]
REQUIRED. Password for the Administrator account of the target OA.

<table><tbody><tr><td>Aliases</td><td>op</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -OAUserName &lt;String&gt;<p>
Aliases [-ou]
REQUIRED. Administrator account of the target OA.

<table><tbody><tr><td>Aliases</td><td>ou</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Report &lt;SwitchParameter&gt;<p>
OPTIONAL. Execute the migration report only. Do not execute the migration process.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VCEMCMS &lt;String&gt;<p>
The IP Address or FQDN of the Virtual Connect Enterprise Manager CMS host.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>8</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VCEMPassword &lt;String&gt;<p>
A Virtual Connect Enterprise Manager Administrator account password.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>10</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VCEMUser &lt;String&gt;<p>
A Virtual Connect Enterprise Manager Administrator account name.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>9</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VCMPassword &lt;String&gt;<p>
Aliases [-vp]
REQUIRED. Password for the Administrator account of Virtual Connect Manager.

<table><tbody><tr><td>Aliases</td><td>vp</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>4</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -VCMUserName &lt;String&gt;<p>
Aliases [-vu]

<table><tbody><tr><td>Aliases</td><td>vu</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -WhatIf &lt;SwitchParameter&gt;<p>


<table><tbody><tr><td>Aliases</td><td>wi</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Management.Automation.PSCustomObject**_
 Valid Enclosure Group resource the appliance will migrate the source enclosure into.



### Return Values

_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 
Async task Resource object for monitoring the enclosure import process.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> $task = Remove-HPOVServerProfile -profile "Profile6"
PS C:\> Wait-HPOVTaskComplete $task.uri
                        
</pre>
Remove the profile specifed by name. Wait for remove to complete.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> $profile = Get-HPOVServerProfile -name "Profile2"
PS C:\> Remove-HPOVServerProfile $profile -confirm:$false
    
</pre>
Remove the profile specifed by $profile. Disable confirmation prompt.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> Get-HPOVServerProfile | Remove-HPOVServerProfile
Search for all profiles and remove them from appliance.PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator 
-VCMPassword hpinvent -licensingIntent OneView
</pre>
Migration will occur and create a new Enclosure Group and new Logical Interconnect Group based on the enclosure serial number.


 <pre> -------------------------- EXAMPLE 4 --------------------------<p>
PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator
-VCMPassword hpinvent -eg "EnclosureGroup1" -licensingIntent OneView
</pre>
Migration will occur and import the target enclosure into an existing Enclosure Group named "EnclosureGroup1"


 <pre> -------------------------- EXAMPLE 5 --------------------------<p>
PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator
-VCMPassword hpinvent -licensingIntent OneView -report -export "c:\VCM-MigrationReports"
The migration report will be executed and the result saved to the file "c:\VCM-MigrationReports\{enclosureName}_{date}.report". 
</pre>
Migration will not be attempted.


 <pre> -------------------------- EXAMPLE 6 --------------------------<p>
PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator
-VCMPassword hpinvent -licensingIntent OneView -VCEMCMS vcemcms.contoso.com -VCEMUser Domain\Adminisrator -VCEMPassword MyPassword
</pre>
Perform a migration of a VCEM managed enclosure to HP OneView.



### Related Links

* [Get-HPOVEnclosure](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosure)
* [Add-HPOVEnclosure](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVEnclosure)
* [Update-HPOVEnclosure](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVEnclosure)
* [Remove-HPOVEnclosure](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVEnclosure)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

## Invoke-HPOVVcmMigration
<p>
Migrate Virtual Connect Manager to HP OneView.

### SYNTAX
<p>
<pre><code>Invoke-HPOVVcmMigration [-OAIPAddress] &lt;OAIPAddress&gt; [-OAUserName] &lt;OAUserName&gt; [-OAPassword] &lt;OAPassword&gt; [-VCMUserName] &lt;VCMUserName&gt; [-VCMPassword] &lt;VCMPassword&gt;[ [-EnclosureGroup] &lt;EnclosureGroup&gt;][ [-LogicalInterconnectGroup] &lt;LogicalInterconnectGroup&gt;] [-licensingIntent] &lt;licensingIntent&gt;[ [-NoWait] &lt;NoWait&gt;][ [-WhatIf] &lt;WhatIf&gt;][ [-Confirm] &lt;Confirm&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Invoke-HPOVVcmMigration [-OAIPAddress] &lt;OAIPAddress&gt; [-OAUserName] &lt;OAUserName&gt; [-OAPassword] &lt;OAPassword&gt; [-VCMUserName] &lt;VCMUserName&gt; [-VCMPassword] &lt;VCMPassword&gt;[ [-EnclosureGroup] &lt;EnclosureGroup&gt;][ [-LogicalInterconnectGroup] &lt;LogicalInterconnectGroup&gt;] [-licensingIntent] &lt;licensingIntent&gt; [-VCEMCMS] &lt;VCEMCMS&gt; [-VCEMUser] &lt;VCEMUser&gt; [-VCEMPassword] &lt;VCEMPassword&gt;[ [-WhatIf] &lt;WhatIf&gt;][ [-Confirm] &lt;Confirm&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Invoke-HPOVVcmMigration [-OAIPAddress] &lt;OAIPAddress&gt; [-OAUserName] &lt;OAUserName&gt; [-OAPassword] &lt;OAPassword&gt; [-VCMUserName] &lt;VCMUserName&gt; [-VCMPassword] &lt;VCMPassword&gt;[ [-EnclosureGroup] &lt;EnclosureGroup&gt;][ [-LogicalInterconnectGroup] &lt;LogicalInterconnectGroup&gt;] [-licensingIntent] &lt;licensingIntent&gt; [-VCEMCMS] &lt;VCEMCMS&gt; [-VCEMUser] &lt;VCEMUser&gt; [-VCEMPassword] &lt;VCEMPassword&gt; [-Report] &lt;Report&gt;[ [-Export] &lt;Export&gt;][ [-WhatIf] &lt;WhatIf&gt;][ [-Confirm] &lt;Confirm&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This function is used to migrate an existing Virtual Connect Manager configuration to HP OneView.  If an enclosure was added to an HP OneView appliance as Monitor-Only, then you must first remove the enclosure from the appliance, and then use this cmdlet to migrate the enclosure.

Using the -VCEMCMS, -VCEMUser and -VCEMPassword parameters, the targeted Virtual Connect Domain can be removed from a Virual Connect Enterprise Manager Domain Group first before initiating the VC Migration tool within the HP OneView appliance.

The required VCEM 7.3/7.4 Patch is available here:  ftp://ftp.hp.com/pub/softlib2/software1/pubsw-generic/p270829882/v106568.

VCEM 7.4.1 or greater users do not require the patch to be installed, as the API is built into 7.4.1 or greater.

It is important to also have a Virtual Connect Domain Backup prior to migration.  You may also want to gather the output from the 'show config -includepoolinfo' VCM CLI command to review or verify resources were migrated successfully.

Please read 'Chapter 9 Planning for enclosure migration from VCM into HP OneView' in the HP OneView 1.20 User Guide for more information about migration and other planning resources.


### Parameters

-OAIPAddress &lt;OAIPAddress&gt;<p>
Aliases [-oaip]
REQUIRED. IP address or FQDN of the Primary Onboard Administrator in the target enclosure.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -OAUserName &lt;OAUserName&gt;<p>
Aliases [-ou]
REQUIRED. Administrator account of the target OA.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -OAPassword &lt;OAPassword&gt;<p>
Aliases [-op]
REQUIRED. Password for the Administrator account of the target OA.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -VCMUserName &lt;VCMUserName&gt;<p>
Aliases [-vu]
REQUIRED. Administrator account for Virtual Connect Manager.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>4</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -VCMPassword &lt;VCMPassword&gt;<p>
Aliases [-vp]
REQUIRED. Password for the Administrator account of Virtual Connect Manager.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>5</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -EnclosureGroup &lt;EnclosureGroup&gt;<p>
Aliases [-eg]
OPTIONAL. The Name, URI or Object of an existing Enclosure Group.  If the Enclosure Group Name does not exist, a new resource with the String value provided will be created.  If omitted, a new Enclosure Group will be created based on the Serial Number of the Enclosure (Example: 'EG_USE1234567A').

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>6</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue, ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -LogicalInterconnectGroup &lt;LogicalInterconnectGroup&gt;<p>
Aliases [-lig]
OPTIONAL. The Name, URI or Object of an existing Logical Interconnect Group.  If the Logical Interconnect Group Name does not exist, a new resource with the String value provided will be created.  If omitted, a new Logical Interconnect Group will be created based on the Serial Number of the Enclosure (Example: 'LIG_USE1234567A').

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>7</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -licensingIntent &lt;licensingIntent&gt;<p>
Aliases [-license, -l]
REQUIRED. Specifies whether the intent is to apply either OneView or OneView w/o iLO licenses to the servers in the enclosure being imported.
        
Accepted values are
            
• OneView
• OneViewNoiLO

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>8</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -VCEMCMS &lt;VCEMCMS&gt;<p>


<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>9</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -VCEMUser &lt;VCEMUser&gt;<p>


<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>10</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -VCEMPassword &lt;VCEMPassword&gt;<p>


<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>11</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -NoWait &lt;NoWait&gt;<p>
OPTIONAL. Do not wait on the migration task to complete. If omitted, the cmdlet will monitor the task to completion before returning control to the caller.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -Report &lt;Report&gt;<p>
OPTIONAL. Execute the migration report only. Do not execute the migration process.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -Export &lt;Export&gt;<p>
REQUIRED if the -report switch is provided.  The directory path in which to save the report output to a file.

• Filename will be created in the format: [path]\{enclsoureName}_{date}.report

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -WhatIf &lt;WhatIf&gt;<p>


<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -Confirm &lt;Confirm&gt;<p>
When attempting to migrate an existing Virtual Connect configuration to the appliance and there are no errors, confirmation is needed.  Use -Confirm:$false to bypass the confirmation.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Management.Automation.PSCustomObject**_
 Valid Enclosure Group resource the appliance will migrate the source enclosure into.


### Return Values

_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 
Async task Resource object for monitoring the enclosure import process.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator -VCMPassword hpinvent -licensingIntent OneView
</pre>
Migration will occur and create a new Enclosure Group and new Logical Interconnect Group based on the enclosure serial number.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator -VCMPassword hpinvent -eg "EnclosureGroup1" -licensingIntent OneView
</pre>
Migration will occur and import the target enclosure into an existing Enclosure Group named "EnclosureGroup1"


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator -VCMPassword hpinvent -licensingIntent OneView -report -export "c:\VCM-MigrationReports"
</pre>
The migration report will be executed and the result saved to the file "c:\VCM-MigrationReports\{enclosureName}_{date}.report". Migration will not be attempted.


 <pre> -------------------------- EXAMPLE 4 --------------------------<p>
PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator -VCMPassword hpinvent -licensingIntent OneView -VCEMCMS vcemcms.contoso.com -VCEMUser Domain\Adminisrator -VCEMPassword MyPassword
</pre>
Perform a migration of a VCEM managed enclosure to HP OneView.



### Related Links

* [Get-HPOVEnclosure](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosure)
* [Add-HPOVEnclosure](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVEnclosure)
* [Update-HPOVEnclosure](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVEnclosure)
* [Remove-HPOVEnclosure](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVEnclosure)


***
<div align=right><a href="#Top">Top</a></div>

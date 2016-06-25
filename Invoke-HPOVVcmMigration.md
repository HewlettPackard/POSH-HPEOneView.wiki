<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Invoke-HPOVVcmMigration

#### SYNOPSIS

Migrate Virtual Connect Manager to HP OneView.

#### SYNTAX

<pre><code> Invoke-HPOVVcmMigration [-OAIPAddress] &lt;String&gt; [-OAUserName] &lt;String&gt; [-OAPassword] &lt;String&gt; [-VCMUserName] &lt;String&gt; [-VCMPassword] &lt;String&gt; [[-EnclosureGroup] &lt;Object&gt;] [[-LogicalInterconnectGroup] &lt;Object&gt;] [-licensingIntent] &lt;String&gt; [[-Async] &lt;SwitchParameter&gt;] [[-ApplianceConnection] &lt;Object&gt;] [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Invoke-HPOVVcmMigration [-OAIPAddress] &lt;String&gt; [-OAUserName] &lt;String&gt; [-OAPassword] &lt;String&gt; [-VCMUserName] &lt;String&gt; [-VCMPassword] &lt;String&gt; [[-EnclosureGroup] &lt;Object&gt;] [[-LogicalInterconnectGroup] &lt;Object&gt;] [-licensingIntent] &lt;String&gt; [-VCEMCMS] &lt;String&gt; [-VCEMUser] &lt;String&gt; [-VCEMPassword] &lt;String&gt; [[-ApplianceConnection] &lt;Object&gt;] [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Invoke-HPOVVcmMigration [-OAIPAddress] &lt;String&gt; [-OAUserName] &lt;String&gt; [-OAPassword] &lt;String&gt; [-VCMUserName] &lt;String&gt; [-VCMPassword] &lt;String&gt; [[-EnclosureGroup] &lt;Object&gt;] [[-LogicalInterconnectGroup] &lt;Object&gt;] [-licensingIntent] &lt;String&gt; [-VCEMCMS] &lt;String&gt; [-VCEMUser] &lt;String&gt; [-VCEMPassword] &lt;String&gt; [-Report] &lt;SwitchParameter&gt; [[-Export] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;] [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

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

#### PARAMETERS


`-OAIPAddress <String>`

	Aliases [-oaip] 

 REQUIRED. IP address or FQDN of the Primary Onboard Administrator in the target enclosure. 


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


`-OAUserName <String>`

	Aliases [-ou] 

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


`-OAPassword <String>`

	Aliases [-op] 

 REQUIRED. Password for the Administrator account of the target OA. 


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


`-VCMUserName <String>`

	Aliases [-vu] 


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


`-VCMPassword <String>`

	Aliases [-vp] 

 REQUIRED. Password for the Administrator account of Virtual Connect Manager. 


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


`-EnclosureGroup [<Object>]`

	Aliases [-eg] 

 OPTIONAL. The Name, URI or Object of an existing Enclosure Group.  If the Enclosure Group Name does not exist, a new resource with the String value provided will be created.  If omitted, a new Enclosure Group will be created based on the Serial Number of the Enclosure (Example: 'EG_USE1234567A'). 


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
<td>true (ByValue, ByPropertyName)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-LogicalInterconnectGroup [<Object>]`

	Aliases [-lig] 

 OPTIONAL. The Name, URI or Object of an existing Logical Interconnect Group.  If the Logical Interconnect Group Name does not exist, a new resource with the String value provided will be created.  If omitted, a new Logical Interconnect Group will be created based on the Serial Number of the Enclosure (Example: 'LIG_USE1234567A'). 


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
<td>7</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByValue, ByPropertyName)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-licensingIntent <String>`

	Aliases [-license, -l] 

 REQUIRED. Specifies whether the intent is to apply either OneView or OneView w/o iLO licenses to the servers in the enclosure  
 being imported. 
  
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
<td>8</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-VCEMCMS <String>`

	The IP Address or FQDN of the Virtual Connect Enterprise Manager CMS host. 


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
<td>9</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-VCEMUser <String>`

	A Virtual Connect Enterprise Manager Administrator account name. 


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
<td>10</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-VCEMPassword <String>`

	A Virtual Connect Enterprise Manager Administrator account password. 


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
<td>11</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Async [<SwitchParameter>]`

	Aliases [-NoWait] 

 OPTIONAL. Do not wait on the migration task to complete. If omitted, the Cmdlet will monitor the task to completion before returning control to the caller. 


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


`-Report <SwitchParameter>`

	OPTIONAL. Execute the migration report only. Do not execute the migration process. 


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


`-Export [<String>]`

	REQUIRED if the -report switch is provided.  The directory path in which to save the report output to a file. 

  
 * Filename will be created in the format: [path]\{enclsoureName}_{date}.report 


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

	Aliases [-appliance] 

 The name of the appliance or list of appliances to execute the command against. 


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
 <p> Valid Enclosure Group resource the appliance will migrate the source enclosure into.
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async task Resource object for monitoring the enclosure import process.
 <p>
#### RELATED LINKS

* [Get-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosure) 
* [Add-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVEnclosure) 
* [Update-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVEnclosure) 
* [Remove-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVEnclosure)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $task = Remove-HPOVServerProfile -profile "Profile6"
PS C:\> Wait-HPOVTaskComplete $task.uri
                        

</pre>
Remove the profile specifed by name. Wait for remove to complete.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $profile = Get-HPOVServerProfile -name "Profile2"
PS C:\> Remove-HPOVServerProfile $profile -confirm:$false
    

</pre>
Remove the profile specifed by $profile. Disable confirmation prompt.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVServerProfile | Remove-HPOVServerProfile
Search for all profiles and remove them from appliance.PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator 
-VCMPassword hpinvent -licensingIntent OneView

</pre>
Migration will occur and create a new Enclosure Group and new Logical Interconnect Group based on the enclosure serial number.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator
-VCMPassword hpinvent -eg "EnclosureGroup1" -licensingIntent OneView

</pre>
Migration will occur and import the target enclosure into an existing Enclosure Group named "EnclosureGroup1"
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator
-VCMPassword hpinvent -licensingIntent OneView -report -export "c:\VCM-MigrationReports"
The migration report will be executed and the result saved to the file "c:\VCM-MigrationReports\{enclosureName}_{date}.report". 

</pre>
Migration will not be attempted.
 
<pre>-------------------------- EXAMPLE 6 --------------------------
        
PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator
-VCMPassword hpinvent -licensingIntent OneView -VCEMCMS vcemcms.contoso.com -VCEMUser Domain\Adminisrator -VCEMPassword MyPassword

</pre>
Perform a migration of a VCEM managed enclosure to HP OneView.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Invoke-HPOVVcmMigration

#### SYNOPSIS

Migrate Virtual Connect Manager to HP OneView.

#### SYNTAX

<pre><code> Invoke-HPOVVcmMigration [-OAIPAddress] &lt;String&gt; [-OAUserName] &lt;String&gt; [-OAPassword] &lt;String&gt; [-VCMUserName] &lt;String&gt; [-VCMPassword] &lt;String&gt; [[-EnclosureGroup] &lt;Object&gt;] [[-LogicalInterconnectGroup] &lt;Object&gt;] [-licensingIntent] &lt;String&gt; [[-NoWait] &lt;SwitchParameter&gt;] [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Invoke-HPOVVcmMigration [-OAIPAddress] &lt;String&gt; [-OAUserName] &lt;String&gt; [-OAPassword] &lt;String&gt; [-VCMUserName] &lt;String&gt; [-VCMPassword] &lt;String&gt; [[-EnclosureGroup] &lt;Object&gt;] [[-LogicalInterconnectGroup] &lt;Object&gt;] [-licensingIntent] &lt;String&gt; [-VCEMCMS] &lt;String&gt; [-VCEMUser] &lt;String&gt; [-VCEMPassword] &lt;String&gt; [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Invoke-HPOVVcmMigration [-OAIPAddress] &lt;String&gt; [-OAUserName] &lt;String&gt; [-OAPassword] &lt;String&gt; [-VCMUserName] &lt;String&gt; [-VCMPassword] &lt;String&gt; [[-EnclosureGroup] &lt;Object&gt;] [[-LogicalInterconnectGroup] &lt;Object&gt;] [-licensingIntent] &lt;String&gt; [-VCEMCMS] &lt;String&gt; [-VCEMUser] &lt;String&gt; [-VCEMPassword] &lt;String&gt; [-Report] &lt;SwitchParameter&gt; [[-Export] &lt;String&gt;] [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This function is used to migrate an existing Virtual Connect Manager configuration to HP OneView.  If an enclosure was added to an HP OneView appliance as Monitor-Only, then you must first remove the enclosure from the appliance, and then use this cmdlet to migrate the enclosure.

Using the -VCEMCMS, -VCEMUser and -VCEMPassword parameters, the targeted Virtual Connect Domain can be removed from a Virual Connect Enterprise Manager Domain Group first before initiating the VC Migration tool within the HP OneView appliance.

The required VCEM 7.3/7.4 Patch is available here:  ftp://ftp.hp.com/pub/softlib2/software1/pubsw-generic/p270829882/v106568.

VCEM 7.4.1 or greater users do not require the patch to be installed, as the API is built into 7.4.1 or greater.

It is important to also have a Virtual Connect Domain Backup prior to migration.  You may also want to gather the output from the 'show config -includepoolinfo' VCM CLI command to review or verify resources were migrated successfully.

Please read 'Chapter 9 Planning for enclosure migration from VCM into HP OneView' in the HP OneView 1.20 User Guide for more information about migration and other planning resources.

#### PARAMETERS


`-OAIPAddress <String>`

	Aliases [-oaip] 

 REQUIRED. IP address or FQDN of the Primary Onboard Administrator in the target enclosure. 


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


`-OAUserName <String>`

	Aliases [-ou] 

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


`-OAPassword <String>`

	Aliases [-op] 

 REQUIRED. Password for the Administrator account of the target OA. 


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


`-VCMUserName <String>`

	Aliases [-vu] 

 REQUIRED. Administrator account for Virtual Connect Manager. 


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


`-VCMPassword <String>`

	Aliases [-vp] 

 REQUIRED. Password for the Administrator account of Virtual Connect Manager. 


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


`-EnclosureGroup [<Object>]`

	Aliases [-eg] 

 OPTIONAL. The Name, URI or Object of an existing Enclosure Group.  If the Enclosure Group Name does not exist, a new resource with the String value provided will be created.  If omitted, a new Enclosure Group will be created based on the Serial Number of the Enclosure (Example: 'EG_USE1234567A'). 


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
<td>true (ByValue, ByPropertyName)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-LogicalInterconnectGroup [<Object>]`

	Aliases [-lig] 

 OPTIONAL. The Name, URI or Object of an existing Logical Interconnect Group.  If the Logical Interconnect Group Name does not exist, a new resource with the String value provided will be created.  If omitted, a new Logical Interconnect Group will be created based on the Serial Number of the Enclosure (Example: 'LIG_USE1234567A'). 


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
<td>7</td></tr>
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
<td>8</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-VCEMCMS <String>`

	 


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
<td>9</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-VCEMUser <String>`

	 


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
<td>10</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-VCEMPassword <String>`

	 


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
<td>11</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-NoWait [<SwitchParameter>]`

	OPTIONAL. Do not wait on the migration task to complete. If omitted, the cmdlet will monitor the task to completion before returning control to the caller. 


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


`-Report <SwitchParameter>`

	OPTIONAL. Execute the migration report only. Do not execute the migration process. 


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


`-Export [<String>]`

	REQUIRED if the -report switch is provided.  The directory path in which to save the report output to a file. 

  
 * Filename will be created in the format: [path]\{enclsoureName}_{date}.report 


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

	When attempting to migrate an existing Virtual Connect configuration to the appliance and there are no errors, confirmation is needed.  Use -Confirm:$false to bypass the confirmation. 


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
 <p> Valid Enclosure Group resource the appliance will migrate the source enclosure into.
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async task Resource object for monitoring the enclosure import process.
 <p>
#### RELATED LINKS

* [Get-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosure) 
* [Add-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVEnclosure) 
* [Update-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVEnclosure) 
* [Remove-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVEnclosure)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator -VCMPassword hpinvent -licensingIntent OneView

</pre>
Migration will occur and create a new Enclosure Group and new Logical Interconnect Group based on the enclosure serial number.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator -VCMPassword hpinvent -eg "EnclosureGroup1" -licensingIntent OneView

</pre>
Migration will occur and import the target enclosure into an existing Enclosure Group named "EnclosureGroup1"
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator -VCMPassword hpinvent -licensingIntent OneView -report -export "c:\VCM-MigrationReports"

</pre>
The migration report will be executed and the result saved to the file "c:\VCM-MigrationReports\{enclosureName}_{date}.report". Migration will not be attempted.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Invoke-HPOVVcmMigration -OAIPAddress 192.168.19.40 -OAUserName Administrator -OAPassword hpinvent -VCMUserName Administrator -VCMPassword hpinvent -licensingIntent OneView -VCEMCMS vcemcms.contoso.com -VCEMUser Domain\Adminisrator -VCEMPassword MyPassword

</pre>
Perform a migration of a VCEM managed enclosure to HP OneView.

            
            

***
<div align=right><a href="#Top">Top</a></div>



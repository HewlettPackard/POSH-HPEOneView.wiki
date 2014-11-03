<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Add-HPOVEnclosure

#### SYNOPSIS

Import an enclosure.

#### SYNTAX
<pre><code>
Add-HPOVEnclosure [-hostname] &lt;String&gt; [-enclGroupName] &lt;String&gt; [-username] &lt;String&gt; [-password] &lt;String&gt; [-licensingIntent] &lt;String&gt; [[-fwBaselineIsoFilename] &lt;String&gt;] [[-Force] &lt;SwitchParameter&gt;] [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]
</code></pre>

#### DESCRIPTION
This cmdlet will import an enclosure for HP OneView management.  The Onboard Administrator needs to have at least an IP Address for each OA module, and a valid Administrator account.  An Enclosure Group must also be created.
	
Add-HPOVEnclosure will attempt a connection to the XML Reply interface to examine if an existing VC Domain is present.  If so, you are prompted if you wish to continue and force import the enclosure.  FORCE IMPORT OF AN ENCLOSURE WILL DELETE ANY EXISTING VC DOMAIN CONFIGURATION, AND NOT PERFORM ANY VC DOMAIN CONFIGURATION MIGRATION.  PLEASE BACKUP YOUR VC DOMAIN IF YOU WISH TO RESTORE TO ITS ORIGINAL CONFIGURATION.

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

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

    Async task Resource object for monitoring the enclosure import process.

    

#### RELATED LINKS

* [Get-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVEnclosure) 
* [New-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVEnclosureGroup) 
* [Get-hpovSppFile] (https://github.com/HewlettPackard/POSH-HPOneView/Get-hpovSppFile) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/Wait-HPOVTaskComplete)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Add-HPOVEnclosure -oa "192.168.1.1" -enclGroupName EG1 -user admin -pass hpinvent -license OneView
</pre></code>
Add a new enclosure to the appliance, using the EG1 Enclosure Group.
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Add-HPOVEnclosure -oa "192.168.1.1" -enclGroupName EG1 -user admin -pass hpinvent -license OneView -confirm:$false
</pre></code>
Add a new enclosure to the appliance, using the EG1 Enclosure Group, and force add the target enclosure.

THIS IS A DISTRUCTIVE PROCESS IF AN EXISTING VC DOMAIN EXISTS.

            
            
***
<div align=right><a href="#Top">Top</a></div>


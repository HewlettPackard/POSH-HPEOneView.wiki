<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Join-HPOVServerProfileToTemplate

#### SYNOPSIS

Attach an existing server profile to a server profile template

#### SYNTAX

<pre><code> Join-HPOVServerProfileToTemplate [-template] &lt;Object&gt; [-profile] &lt;Object&gt; [[-ApplianceConnection] &lt;Array&gt;] [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Binds a server profile resource to the provided server profile template

#### PARAMETERS


`-template <Object>`

	A server profile template name, URI, or resource object 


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


`-profile <Object>`

	 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ApplianceConnection [<Array>]`

	The dns name or IP Address of the specific appliance on which to execute the command 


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
<td>$Global:ConnectedSessions </td></tr>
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
_**HPOneView.ServerProfile [System.Management.Automation.PSCustomObject]**_
 <p> A PSCustom object representing a server profile template resource retrieved from the HPE OneView appliance
 <p>

#### OUTPUTS
_**System.Collections.ArrayList<HPOneView.Appliance.AsyncTask>**_
 <p> Collection of task resource objects.
 <p> _**HPOneView.Appliance.AsyncTask [System.Management.Automation.PSCustomObject]**_
 <p> An HPE OneView task resource object.
 <p>
#### RELATED LINKS

* [Get-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServer) 
* [Copy-HPOVServerProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Copy-HPOVServerProfile) 
* [New-HPOVServerProfileAssign] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfileAssign) 
* [Remove-HPOVServerProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVServerProfile) 
* [Get-HPOVServerProfileTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServerProfileTemplate) 
* [New-HPOVServerProfileTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfileTemplate) 
* [Remove-HPOVServerProfileTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVServerProfileTemplate) 
* [ConvertTo-HPOVServerProfileTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/ConvertTo-HPOVServerProfileTemplate) 
* [Get-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosure) 
* [Get-HPOVServerHardwareType] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServerHardwareType) 
* [New-HPOVServerProfileConnection] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfileConnection) 
* [Get-HPOVServerProfileConnectionList] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServerProfileConnectionList) 
* [New-HPOVServerProfileAttachVolume] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfileAttachVolume) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Join-HPOVServerProfileToTemplate -template "MyTemplate" -profile "MyProfile" -appliance hpOneView.contoso.com

</pre>
Attaches the server profile template named MyTemplate to the server profile name MyProfile on the OneView appliance hpOneView.contoso.com
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $p = Get-HPOVServerProfile "myProfile"
PS C:\> Get-HPOVServerProfileTemplate "myTemplate" | Join-HPOVServerProfileToTemplate -profile $p -appliance hpOneView.contoso.com


</pre>
Attaches the server profile template named MyTemplate to the server profile name MyProfile on the OneView appliance hpOneView.contoso.com

            
            

***
<div align=right><a href="#Top">Top</a></div>



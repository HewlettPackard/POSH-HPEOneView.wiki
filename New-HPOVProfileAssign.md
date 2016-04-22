<a name="top"></a>
#### <a href="#120">Library Version 1.20</a>

<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

New-HPOVProfileAssign

#### SYNOPSIS

Unassign or Reassign an existing Server Profile.

#### SYNTAX

<pre><code> New-HPOVProfileAssign [-Profile] &lt;Object&gt; [-Server] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVProfileAssign [-Profile] &lt;Object&gt; [[-Unassigned] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet is used to unassign or reassign an existing HP OneView Server Profile.

#### PARAMETERS


`-Profile <Object>`

	The name of the server profile resource to modify assignment. 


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


`-Server <Object>`

	The server hardware resource where the new profile is to be applied.  This is normally retrieved with a 'Get-HPOVServer' call, and the Server state property should be "NoProfileApplied".  Can also be the Server Hardware name or URI. 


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


`-Unassigned [<SwitchParameter>]`

	 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Server Profile resource object from Get-HPOVProfile.
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> If successful returns a task resource which may be polled to follow the progress of the profile creation.  Otherwise, a request validation error will be returned.
 <p>
#### RELATED LINKS

* [Get-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServer) 
* [Get-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVProfile) 
* [New-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVProfile) 
* [Copy-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Copy-HPOVProfile) 
* [Remove-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVProfile) 
* [Get-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosure) 
* [Get-HPOVServerHardwareType] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServerHardwareType) 
* [New-HPOVProfileConnection] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVProfileConnection) 
* [Get-HPOVProfileConnectionList] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVProfileConnectionList) 
* [New-HPOVProfileAttachVolume] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVProfileAttachVolume) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $sp = Get-HPOVProfile 'Profile 1'
PS C:\> New-HPOVProfileAssign -Profile $sp -Server 'Encl1, Bay 10' | Wait-HPOVTaskComplete


</pre>
Get 'Profile 1' Server Profile and assign it to 'Encl1, Bay 10', then wait for the async task to complete.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVProfile 'Profile 1' | New-HPOVProfileAssign -unassign | Wait-HPOVTaskComplete

</pre>
Get 'Profile 1' Server Profile and unassign it, then wait for the async task to complete.

            
            

***
<div align=right><a href="#Top">Top</a></div>



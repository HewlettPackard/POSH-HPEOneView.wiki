<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVServerProfileTemplate

#### SYNOPSIS

Retrieve Server Profile Template resource(s).

#### SYNTAX

<pre><code> Get-HPOVServerProfileTemplate [[-name] &lt;String&gt;] [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVServerProfileTemplate [[-name] &lt;String&gt;] [[-ApplianceConnection] &lt;Array&gt;] [-export] &lt;SwitchParameter&gt; [-location] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVServerProfileTemplate [[-name] &lt;String&gt;] [-detailed] &lt;SwitchParameter&gt; [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will obtain a collection of Server Profile Template resources, or a specific Server Profile Template with the specified name. It 
returns all aspects of the Server Profile Template.
    
This will also provide the ability to export Server Profile Template objects to their own JSON encoded file.  All appliance unique properties (minus the Server Hardware Type, Enclosure Group, and Connection Network assignment) are removed.  Connection layout, assigned addresses, networks, bandwidth, BIOS, Boot Order, Firmware settings will all be retained.  Assigned Address types will change from Virtual to UserDefined in order to retain their assignment.

#### PARAMETERS


`-name [<String>]`

	The name of the specific Server Profile Template resource to retrieve 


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


`-detailed <SwitchParameter>`

	Displays detailed information about the Server Profile Template in tabular format 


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


`-ApplianceConnection [<Array>]`

	 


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
<td>${Global:ConnectedSessions} </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-export <SwitchParameter>`

	Aliases [-x] 

 Switch used to export Server Profile Template object to JSON encoded file. 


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


`-location <String>`

	Aliases [-save] 

 Location where to save the Server Profile Template file. 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> <p>
#### RELATED LINKS

* [New-HPOVServerProfileTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfileTemplate) 
* [ConvertTo-HPOVServerProfileTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/ConvertTo-HPOVServerProfileTemplate) 
* [Get-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServer) 
* [Add-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVServer) 
* [Get-HPOVServerProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServerProfile) 
* [New-HPOVServerProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfile) 
* [New-HPOVServerProfileAssign] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfileAssign) 
* [Copy-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Copy-HPOVProfile) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $templates = Get-HPOVServerProfileTemplate

</pre>
Return all the server profile  templates managed by the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $template = Get-HPOVServerProfileTemplate "SA"

</pre>
Return the server profile template resource with name "SA".
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $profiletemplates = Get-HPOVServerProfileTemplate profile*

</pre>
Return server profile  template resources that match 'profile*'.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVServerProfileTemplate -list

</pre>
Generate a list of all server profiles.
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> Get-HPOVServerProfileTemplate -name 'test 1' -list
Profile Name   Managing BIOS Managing Firmware Assigned      State
------------   ------------- ----------------- --------      -----
Test 1                 False             False Unassigned    Normal
    

</pre>
Generate a report of a specific server profile template.
 
<pre>-------------------------- EXAMPLE 6 --------------------------
        
PS C:\> Get-HPOVServerProfileTemplate -list -unassigned
Profile Name   Managing BIOS Managing Firmware Assigned      State
------------   ------------- ----------------- --------      -----
Copy of test 2         False             False Unassigned    Normal
Test 1                 False             False Unassigned    Normal
test 3                 False             False Unassigned    Normal
    

</pre>
Generate a list of all Unassigned server profile templates.
 
<pre>-------------------------- EXAMPLE 7 --------------------------
        
PS C:\> Get-HPOVServerProfileTemplate -export -location c:\profiles

</pre>
Save all Server Profile Template objects to their own backup file to C:\profiles.
 
<pre>-------------------------- EXAMPLE 8 --------------------------
        
PS C:\> Get-HPOVServerProfileTemplate -name Profile1 -export -location c:\profiles

</pre>
Save Profile1 Server Profile  template object to its own backup file in C:\pro

            
            

***
<div align=right><a href="#Top">Top</a></div>



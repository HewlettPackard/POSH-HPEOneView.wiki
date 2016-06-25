<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVServerProfileTemplate

#### SYNOPSIS

Retrieve Server Profile Template resource(s).

#### SYNTAX

<pre><code> Get-HPOVServerProfileTemplate [[-Name] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVServerProfileTemplate [[-Name] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;] [-Export] &lt;SwitchParameter&gt; [-Location] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVServerProfileTemplate [[-Name] &lt;String&gt;] [-Detailed] &lt;SwitchParameter&gt; [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will obtain a collection of Server Profile Template resources, or a specific Server Profile Template with the specified name. It returns all aspects of the Server Profile Template.
    
This will also provide the ability to export Server Profile Template objects to their own JSON encoded file.  All appliance unique properties (minus the Server Hardware Type, Enclosure Group, and Connection Network assignment) are removed.  Connection layout, assigned addresses, networks, bandwidth, BIOS, Boot Order, Firmware settings will all be retained.  Assigned Address types will change from Virtual to UserDefined in order to retain their assignment.

#### PARAMETERS


`-Name [<String>]`

	The name of the specific Server Profile Template resource to retrieve. 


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


`-Detailed <SwitchParameter>`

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


`-ApplianceConnection [<Object>]`

	Aliases [-Appliance] 

  
 Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). 
  
 Default Value: ${Global:ConnectedSessions} | ? Default 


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


`-Export <SwitchParameter>`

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


`-Location <String>`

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
_**HPOneView.ServerProfileTemplate [System.Management.Automation.PSCustomObject]**_
 <p> Single Server Profile Tempalte resource.
 <p> _**System.Collections.ArrayList <HPOneView.ServerProfileTemplate>**_
 <p> Multiple Server Profile Tempalte resources.
 <p>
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
        
PS C:\> Get-HPOVServerProfileTemplate -name 'Hypervisor Gen9 Compute Node Template'
Name                                  Status Server Hardware Type Enclosure Group Affinity Server Profiles
----                                  ------ -------------------- --------------- -------- ---------------
Hypervisor Gen9 Compute Node Template OK     BL460c Gen9 1        Hypervisor EG 1 Bay      Node 1


</pre>
Return the server profile template resource with name 'Hypervisor Gen9 Compute Node Template'.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $profiletemplates = Get-HPOVServerProfileTemplate profile*

</pre>
Return server profile  template resources that match 'profile*'.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVServerProfileTemplate -export -location c:\profiles

</pre>
Save all Server Profile Template objects to their own backup file to C:\profiles.
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> Get-HPOVServerProfileTemplate -name Profile1 -export -location c:\profiles

</pre>
Save Profile1 Server Profile  template object to its own backup file in C:\pro

            
            

***
<div align=right><a href="#Top">Top</a></div>



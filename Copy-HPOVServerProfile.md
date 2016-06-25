<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Copy-HPOVServerProfile

#### SYNOPSIS

Copy Server Profile

#### SYNTAX

<pre><code> Copy-HPOVServerProfile [-SourceName] &lt;Object&gt; [[-DestinationName] &lt;String&gt;] [[-Assign] &lt;Object&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will copy a source Server Profile to a new instance  You can assign the copy to an existing Server Device, or 
specify 'unassigned'.

#### PARAMETERS


`-SourceName <Object>`

	Aliases [-sname] 

 The Name, URI or the Resource Object of the source server profile to be copied. 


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


`-DestinationName [<String>]`

	Aliases [-dname] 

 The name of the destination server profile that will be created.  If omitted, the new name will have "Copy of "  
 prefixed to the source name. 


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


`-Assign [<Object>]`

	The name, URI, or object of the target server to assign the new profile to.  If omitted, profile will be 'unassigned' 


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
<td>3</td></tr>
<tr>
<td>Default value</td>
<td>unassigned </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ApplianceConnection [<Object>]`

	Aliases [-Appliance] 

  
 Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used. 
  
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
<td>true (ByPropertyName)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Server Profile resource object
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Profile Create async task
 <p>
#### RELATED LINKS

* [Get-HPOVServerProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServerProfile) 
* [Update-HPOVServerProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVServerProfile) 
* [New-HPOVServerProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfile) 
* [New-HPOVServerProfileAssign] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfileAssign) 
* [Remove-HPOVServerProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVServerProfile) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Copy-HPOVServerProfile "Profile 1"

</pre>
Copy "Profile 1" to a new Server Profile that is unassigned and named "Copy of Profile 1".
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Copy-HPOVServerProfile "Profile 1" "Profile 2"

</pre>
Copy "Profile 1" to a new Server Profile that is unassigned and named "Profile 2".
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Copy-HPOVServerProfile "Profile 1" "Profile 2" -assign "Encl1, Bay 9"

</pre>
Copy "Profile 1" to a new Server Profile that is assigned to "Encl1, Bay 9" named "Profile 2".
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVServerProfile "Profile 1" | Copy-HPOVServerProfile
Use the Get-HPOVServerProfile Cmdlet and pipe to Copy-HPOVServerProfile, where the copied profile name will be "Copy of Profile 1" and 

</pre>
unassigned.
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> 11..16 | % { Copy-HPOVServerProfile "Profile Template" "Profile $_" "Encl1, bay $_" }

</pre>
Copy 5 Server Profiles from "Profile Template" that will be assigned to bays 11 - 16 of Encl1.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="top"></a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Copy-HPOVProfile

#### SYNOPSIS

Copy Server Profile

#### SYNTAX

<pre><code> Copy-HPOVProfile [-SourceName] &lt;Object&gt; [[-DestinationName] &lt;String&gt;] [[-assign] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will copy a source Server Profile to a new instance  You can assign the copy to an existing Server Device, or specify 'unassigned'.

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

 The name of the destination server profile that will be created.  If omitted, the new name will have "Copy of " prefixed to the source name. 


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


`-assign [<Object>]`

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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Server Profile resource object
 <p> _**System.String**_
 <p> Server Profile Name or URI
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Profile Create async task
 <p>
#### RELATED LINKS

* [Get-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVProfile) 
* [New-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVProfile) 
* [New-HPOVProfileAssign] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVProfileAssign) 
* [Remove-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVProfile) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Copy-HPOVProfile "Profile 1"

</pre>
Copy "Profile 1" to a new Server Profile that is unassigned and named "Copy of Profile 1".
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Copy-HPOVProfile "Profile 1" "Profile 2"

</pre>
Copy "Profile 1" to a new Server Profile that is unassigned and named "Profile 2".
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Copy-HPOVProfile "Profile 1" "Profile 2" -assign "Encl1, Bay 9"

</pre>
Copy "Profile 1" to a new Server Profile that is assigned to "Encl1, Bay 9" named "Profile 2".
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVProfile "Profile 1" | Copy-HPOVProfile

</pre>
Use the Get-HPOVProfile CMDLET and pipe to Copy-HPOVProfile, where the copied profile name will be "Copy of Profile 1" and unassigned.
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> 11..16 | % { Copy-HPOVProfile "Profile Template" "Profile $_" "Encl1, bay $_" }

</pre>
Copy 5 Server Profiles from "Profile Template" that will be assigned to bays 11 - 16 of Encl1.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Wait-HPOVTaskStart

#### SYNOPSIS

Wait for a task to start.

#### SYNTAX

<pre><code> Wait-HPOVTaskStart [-task] &lt;Object&gt; [[-timeout] &lt;TimeSpan&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Wait for the given task to "start" (get beyond validation phase) or timeout

#### PARAMETERS


`-task <Object>`

	Aliases [-taskuri] 

 The uri or object of the task resource to wait for. 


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


`-timeout [<TimeSpan>]`

	The time or object to wait for the task to start.  Default is to wait for 20 minutes. 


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
<td>$script:defaultTimeout </td></tr>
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
 <p> Task completion or error message.
 <p>
#### RELATED LINKS

* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete) 
* [Get-HPOVTask] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVTask)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Wait-HPOVTaskstart /rest/tasks/F08EE040-DBA7-4806-BB62-993DD0CB4250

</pre>
Wait for task to start

            
            

***
<div align=right><a href="#Top">Top</a></div>



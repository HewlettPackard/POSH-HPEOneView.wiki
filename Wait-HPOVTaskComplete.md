<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Wait-HPOVTaskComplete

#### SYNOPSIS

Wait for a task to complete.

#### SYNTAX

<pre><code> Wait-HPOVTaskComplete [-Task] &lt;Object&gt; [[-timeout] &lt;TimeSpan&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

HPE OneView utilizes a task subsystem for operations that will take longer than 200ms, and will execute them Asyncrounously.  An async task resource object is created and returned to the caller once the request has passed validation.
        
This blocking Cmdlet assists a caller with monitoring a specific task resource, and will wait for the given task to "complete" (get to a terminal state, including error) or timeout.  The Cmdlet accepts either the task URI or resource object via pipeline.  
        
Once the task is no longer in a running state, the cmlet will return the task resource object.  The caller should examine the taskState property/key for the final task status.

#### PARAMETERS


`-Task <Object>`

	Aliases [-taskUri] 

 The uri of the task resource to wait for. 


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

	The timespan to wait for the task to complete.  Default is to wait for 20 minutes. 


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


`-ApplianceConnection [<Object>]`

	Aliases [-Appliance] 

  
 Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used. 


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
<td>true (ByPropertyName)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**System.String**_
 <p> Task URI
 <p> _**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Task resource object.
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> The finished Task object that includes the task result.
 <p>
#### RELATED LINKS

* [Wait-HPOVTaskStart] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskStart) 
* [Get-HPOVTask] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVTask)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Wait-HPOVTaskComplete /rest/tasks/F08EE040-DBA7-4806-BB62-993DD0CB4250 -ApplianceConnection MyAppliance.domain.com
PS C:\> Waiting for task to complete...Task completed successfully!


</pre>
Wait for task to complete.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Wait-HPOVTaskComplete $task -timeout (New-TimeSpan -minute 10)
PS C:\> Waiting for task to complete...Task completed successfully!


</pre>
Wait for task to complete, modifying the default timeout to 10 minutes.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $svr = Get-HPOVServer "ServerA" -ApplianceConnection MyAppliance.domain.com
PS C:\> $taskResults = New-HPOVServerProfile -name "Profile 1" -server $svr -ApplianceConnection MyAppliance.domain.com | Wait-HPOVTaskComplete


</pre>
Retreive the server details for ServerA, create a Server Profile and pass via pipeline the task resource object.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Wait-HPOVTaskComplete

#### SYNOPSIS

Wait for a task to complete.

#### SYNTAX

<pre><code> Wait-HPOVTaskComplete [-task] &lt;Object&gt; [[-timeout] &lt;TimeSpan&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

HP OneView utilizes a task subsystem for operations that will take longer than 200ms, and will execute them Asyncrounously.  An async task resource object is created and returned to the caller once the request has passed validation.

This blocking cmdlet assists a caller with monitoring a specific task resource, and will wait for the given task to "complete" (get to a terminal state, including error) or timeout.  The cmdlet accepts either the task URI or resource object via pipeline.  

Once the task is no longer in a running state, the cmlet will return the task resource object.  The caller should examine the taskState property/key for the final task status.

#### PARAMETERS


`-task <Object>`

	Aliases [-taskUri] 

 The uri of the task resource to wait for. 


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

	The timespan to wait for the task to complete.  Default is to wait for 20 minutes. 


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
_**System.String**_
 <p> Task URI
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Task resource object.
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> The finished Task object that includes the task result.
 <p>
#### RELATED LINKS

* [Wait-HPOVTaskStart] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskStart) 
* [Get-HPOVTask] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVTask)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Wait-HPOVTaskComplete /rest/tasks/F08EE040-DBA7-4806-BB62-993DD0CB4250
PS C:\> Waiting for task to complete...Task completed successfully!


</pre>
Wait for task to complete.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Wait-HPOVTaskComplete $task -timeout (New-TimeSpan -minute 10)
PS C:\> Waiting for task to complete...Task completed successfully!


</pre>
Wait for task to complete, modifying the default timeout to 10 minutes.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $svr = Get-HPOVServer "ServerA"
PS C:\> $taskResults = New-HPOVProfile -name "Profile 1" -server $svr | Wait-HPOVTaskComplete


</pre>
Retreive the server details for ServerA, create a Server Profile and pass via pipeline the task resource object.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Wait-HPOVTaskComplete

#### SYNOPSIS

Wait for a task to complete.

#### SYNTAX

<pre><code> Wait-HPOVTaskComplete [-task] &lt;Object&gt; [[-timeout] &lt;TimeSpan&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

HP OneView utilizes a task subsystem for operations that will take longer than 200ms, and will execute them Asyncrounously.  An async task resource object is created and returned to the caller once the request has passed validation.
        
This blocking cmdlet assists a caller with monitoring a specific task resource, and will wait for the given task to "complete" (get to a terminal state, including error) or timeout.  The cmdlet accepts either the task URI or resource object via pipeline.  
        
Once the task is no longer in a running state, the cmlet will return the task resource object.  The caller should examine the taskState property/key for the final task status.

#### PARAMETERS


`-task <Object>`

	Aliases [-taskUri] 

 The uri of the task resource to wait for. 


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

	The timespan to wait for the task to complete.  Default is to wait for 20 minutes. 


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
_**System.String**_
 <p> Task URI
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Task resource object.
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> The finished Task object that includes the task result.
 <p>
#### RELATED LINKS

* [Wait-HPOVTaskStart] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskStart) 
* [Get-HPOVTask] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVTask)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Wait-HPOVTaskComplete /rest/tasks/F08EE040-DBA7-4806-BB62-993DD0CB4250
PS C:\> Waiting for task to complete...Task completed successfully!


</pre>
Wait for task to complete.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Wait-HPOVTaskComplete $task -timeout (New-TimeSpan -minute 10)
PS C:\> Waiting for task to complete...Task completed successfully!


</pre>
Wait for task to complete, modifying the default timeout to 10 minutes.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $svr = Get-HPOVServer "ServerA"
PS C:\> $taskResults = New-HPOVProfile -name "Profile 1" -server $svr | Wait-HPOVTaskComplete


</pre>
Retreive the server details for ServerA, create a Server Profile and pass via pipeline the task resource object.

            
            

***
<div align=right><a href="#Top">Top</a></div>



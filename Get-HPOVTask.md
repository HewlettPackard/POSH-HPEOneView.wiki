<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVTask

#### SYNOPSIS

Retrieve Task resource(s).

#### SYNTAX

<pre><code> Get-HPOVTask [[-TaskName] &lt;String&gt;] [[-Resource] &lt;Object&gt;] [[-State] &lt;String&gt;] [[-Count] &lt;Int32&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVTask [[-TaskName] &lt;String&gt;] [[-ResourceCategory] &lt;String&gt;] [[-State] &lt;String&gt;] [[-Count] &lt;Int32&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain a collection of task resources which have the specified name and/or state.  The returned data will include the task name, owner, state and status.

#### PARAMETERS


`-TaskName [<String>]`

	Aliases [-Name] 

 The name of the task resource to be returned.  All names will match if omitted. 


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


`-Resource [<Object>]`

	Related resource Name, URI or Object to the task. To be used for filtering tasks specific to a resource object (i.e. Server Profile). 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ResourceCategory [<String>]`

	Aliases [-Category] 

 Specify the Resource Category to filter task results to.  Cannot be combined with Resource parameter. 
  
 Some examples are: 
  
 * ethernet-networks 
 * fc-networks 
 * power-devices 
 * unmanaged-devices 
 * server-profiles 
 * server-hardware 
 * enclosures 
 * enclosure-groups 
 * interconnects 
 * logical-interconnects 
 * logical-interconnect-groups 
 * appliance 
 * firmware-drivers 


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


`-State [<String>]`

	The state of the task resource a to be returned. May be one of the following strings: 

  
 	* Unknown 
 	* New 
 	* Running 
 	* Suspended 
 	* Terminated 
 	* Killed 
 	* Completed 
 	* Error 
 	* Warning 
 	 
 All states will match if omitted.  All tasks will be returned if both names and state are omitted. 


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


`-Count [<Int32>]`

	Specify the maximum amount of task objects to return.  0 will return all found task objects. 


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
<td>0 </td></tr>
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
_**System.String **_
 <p> Resource Name or URI
 <p> _**System.Management.Automation.PSCustomObject **_
 <p> Resource Object to retrieve task resources of.
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Single Task resource.
 <p> _**System.Collections.ArrayList <HPOneView.Appliance.TaskResource>**_
 <p> Multiple Task resources or formatted table list of tasks.
 <p> _**The matching task resources.**_
 <p> <p>
#### RELATED LINKS

* [Wait-HPOVTaskAccepted] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskAccepted) 
* [Wait-HPOVTaskStart] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskStart) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $tasks = Get-HPOVTask -state Error

</pre>
Return all the tasks with a taskState='Error'
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVServerProfile "Server 1" | Get-HPOVTask -State Completed

</pre>
Return completed (successful) tasks associated with the 'Server 1' Server Profile.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVTask -count 10

</pre>
Display the 10 most recent tasks from the specified appliance connection.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVTask

#### SYNOPSIS

Retrieve Task resource(s).

#### SYNTAX

<pre><code> Get-HPOVTask [[-TaskName] &lt;String&gt;] [[-Resource] &lt;Object&gt;] [[-State] &lt;String&gt;] [[-Count] &lt;Int32&gt;] [[-List] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVTask [[-TaskName] &lt;String&gt;] [[-ResourceCategory] &lt;String&gt;] [[-State] &lt;String&gt;] [[-Count] &lt;Int32&gt;] [[-List] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain a collection of task resources which have the specified name and/or state.  The returned data will include the task name, owner, state and status.

#### PARAMETERS


`-TaskName [<String>]`

	Aliases [-Name] 

 The name of the task resource to be returned.  All names will match if omitted. 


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


`-Resource [<Object>]`

	Related resource Name, URI or Object to the task. To be used for filtering tasks specific to a resource object (i.e. Server Profile). 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ResourceCategory [<String>]`

	Aliases [-Category] 

 Specify the Resource Category to filter task results to.  Cannot be combined with Resource parameter. 
  
 Some examples are: 
  
 * ethernet-networks 
 * fc-networks 
 * power-devices 
 * unmanaged-devices 
 * server-profiles 
 * server-hardware 
 * enclosures 
 * enclosure-groups 
 * interconnects 
 * logical-interconnects 
 * logical-interconnect-groups 
 * appliance 
 * firmware-drivers 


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


`-State [<String>]`

	The state of the task resource a to be returned. May be one of the following strings: 

  
 * Unknown 
 * New 
 * Running 
 * Suspended 
 * Terminated 
 * Killed 
 * Completed 
 * Error 
 * Warning 
  
 All states will match if omitted.  All tasks will be returned if both names and state are omitted. 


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


`-Count [<Int32>]`

	Specify the maximum amount of task objects to return.  0 will return all found task objects. 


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
<td>0 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-List [<SwitchParameter>]`

	Deprecated. Display task resources in a formatted table. 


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
_**System.String **_
 <p> Resource Name or URI
 <p> _**System.Management.Automation.PSCustomObject **_
 <p> Resource Object to retrieve task resources of.
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Single Task resource.
 <p> _**System.Array**_
 <p> Multiple Task resources or formatted table list of tasks.
 <p> _**The matching task resources.**_
 <p> <p>
#### RELATED LINKS

* [Wait-HPOVTaskAccepted] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskAccepted) 
* [Wait-HPOVTaskStart] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskStart) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $tasks = Get-HPOVTask -state Error

</pre>
Return all the tasks with a taskState='Error'
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVProfile "Server 1" | Get-HPOVTask -State Completed

</pre>
Return completed (successful) tasks associated with the 'Server 1' Server Profile.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVTask -count 10

</pre>
Display the 10 most recent tasks.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVTask

#### SYNOPSIS

Retrieve Task resource(s).

#### SYNTAX

<pre><code> Get-HPOVTask [[-TaskName] &lt;String&gt;] [[-Resource] &lt;Object&gt;] [[-State] &lt;String&gt;] [[-Count] &lt;Int32&gt;] [[-List] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVTask [[-TaskName] &lt;String&gt;] [[-ResourceCategory] &lt;String&gt;] [[-State] &lt;String&gt;] [[-Count] &lt;Int32&gt;] [[-List] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain a collection of task resources which have the specified name and/or state.  The returned data will include the task name, owner, state and status.

#### PARAMETERS


`-TaskName [<String>]`

	Aliases [-Name] 

 The name of the task resource to be returned.  All names will match if omitted. 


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


`-Resource [<Object>]`

	Related resource Name, URI or Object to the task. To be used for filtering tasks specific to a resource object (i.e. Server Profile). 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ResourceCategory [<String>]`

	Aliases [-Category] 

 Specify the Resource Category to filter task results to.  Cannot be combined with Resource parameter. 
  
 Some examples are: 
  
 * ethernet-networks 
 * fc-networks 
 * power-devices 
 * unmanaged-devices 
 * server-profiles 
 * server-hardware 
 * enclosures 
 * enclosure-groups 
 * interconnects 
 * logical-interconnects 
 * logical-interconnect-groups 
 * appliance 
 * firmware-drivers 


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


`-State [<String>]`

	The state of the task resource a to be returned. May be one of the following strings: 

  
 	* Unknown 
 	* New 
 	* Running 
 	* Suspended 
 	* Terminated 
 	* Killed 
 	* Completed 
 	* Error 
 	* Warning 
 	 
 All states will match if omitted.  All tasks will be returned if both names and state are omitted. 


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


`-Count [<Int32>]`

	Specify the maximum amount of task objects to return.  0 will return all found task objects. 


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
<td>0 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-List [<SwitchParameter>]`

	Display task resources in a formatted table. 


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
_**System.String **_
 <p> Resource Name or URI
 <p> _**System.Management.Automation.PSCustomObject **_
 <p> Resource Object to retrieve task resources of.
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Single Task resource.
 <p> _**System.Array**_
 <p> Multiple Task resources or formatted table list of tasks.
 <p> _**The matching task resources.**_
 <p> <p>
#### RELATED LINKS

* [Wait-HPOVTaskAccepted] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskAccepted) 
* [Wait-HPOVTaskStart] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskStart) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $tasks = Get-HPOVTask -state Error

</pre>
Return all the tasks with a taskState='Error'
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVProfile "Server 1" | Get-HPOVTask -State Completed

</pre>
Return completed (successful) tasks associated with the 'Server 1' Server Profile.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVTask -count 10 -list
Name                     State                    Resource                               % Complete Started                  Last Updated
----                     -----                    --------                               ---------- -------                  ------------
BACKGROUND_REFRESH       Completed                ThreePAR7200-4446                             100 9/17/2014 11:39:19 PM    9/17/2014 11:39:21 PM
BACKGROUND_REFRESH       Completed                ThreePAR7200-4564                             100 9/17/2014 11:34:14 PM    9/17/2014 11:34:18 PM
Add                      Completed                HP Service Pack for                           100 9/17/2014 9:13:54 PM     9/17/2014 9:27:29 PM
                                                    ProLiant
Create                   Completed                profile 55                                    100 9/17/2014 6:28:22 PM     9/17/2014 6:28:24 PM
Update                   Completed                profile2                                      100 9/17/2014 6:02:39 PM     9/17/2014 6:02:40 PM
Create                   Completed                Copy of profile 1                             100 9/17/2014 6:02:20 PM     9/17/2014 6:02:21 PM
Create                   Completed                profile4                                      100 9/17/2014 5:59:38 PM     9/17/2014 5:59:40 PM
Create                   Completed                profile3                                      100 9/17/2014 5:57:43 PM     9/17/2014 5:57:45 PM
Create                   Error                    Unable to create                              100 9/17/2014 5:55:10 PM     9/17/2014 5:55:10 PM
                                                    storage volume
                                                    attachment for the
                                                    volume /rest/storage-vol
                                                    umes/7F32DFA8-FBF4-480C-
                                                    BA83-40A3288BDA60.
Create                   Error                    profile2                                      100 9/17/2014 5:55:08 PM     9/17/2014 5:55:13 PM
        
        
Done. 10 task resource(s) found.
        

</pre>
Display formatted table of the 10 most recent tasks.

            
            

***
<div align=right><a href="#Top">Top</a></div>



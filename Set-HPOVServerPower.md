<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Set-HPOVServerPower

#### SYNOPSIS

Set the power state of a server.

#### SYNTAX

<pre><code> Set-HPOVServerPower [-server] &lt;Object&gt; [[-powerState] &lt;String&gt;] [[-powerControl] &lt;String&gt;] [-ApplianceConnection] &lt;Object&gt; [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

[Deprecated] Please note this Cmdlet is being deprecated for in favor of Start-HPOVServer, Stop-HPOVServer and Restart-HPOVServer Cmdlets.  Please update your scripts accordingly.

Set the power state of the server using the virtual power button.

#### PARAMETERS


`-server <Object>`

	Aliases [-name, -uri, -serverUri] 

 The server object, URI or Name, or can be a Server Profile object. 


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


`-powerState [<String>]`

	Optional power state.  Default is On, other option is Off 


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
<td>On </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-powerControl [<String>]`

	Optional setting to control the virtual power button.  Default is MomentaryPress, other options are PressAndHold, ColdBoot and Reset 

  
 Current state powerState powerControl   Result 
 ------------- ---------- ------------   ------ 
 OnOn MomentaryPress Exception: cannot achieve desired power state via the specified power control 
 OnOn PressAndHold   Exception: cannot achieve desired power state via the specified power control 
 OnOn ColdBoot   OK 
 OnOn Reset  OK 
 OnOffMomentaryPress OK (just have to assume that there?s an OS on the server and it will power off the server someday?) 
 OnOffPressAndHold   OK 
 OnOffColdBoot   Exception: cannot achieve desired power state via the specified power control 
 OnOffReset  Exception: cannot achieve desired power state via the specified power control 
 Off   On MomentaryPress OK 
 Off   On PressAndHold   Exception: cannot achieve desired power state via the specified power control 
 Off   On ColdBoot   Exception: cannot achieve desired power state via the specified power control 
 Off   On Reset  Exception: cannot achieve desired power state via the specified power control 
 Off   OffMomentaryPress Exception: cannot achieve desired power state via the specified power control 
 Off   OffPressAndHold   Exception: cannot achieve desired power state via the specified power control 
 Off   OffColdBoot   Exception: cannot achieve desired power state via the specified power control 
 Off   OffReset  Exception: cannot achieve desired power state via the specified power control 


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
<td>MomentaryPress </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ApplianceConnection <Object>`

	Aliases [-Appliance] 

  
 Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used. 
  
 Default Value: ${Global:ConnectSessions} | ? Default 
  
  
 [Object]$ApplianceConnection = (${Global:ConnectedSessions} | ? Default) 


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
<td>(${Global:ConnectedSessions} | ? Default) </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByPropertyName)</td></tr>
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
_**System.String**_
 <p> Server Hardware Name
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Server Hardware Resource
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Server Profile Resource
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async task that tracks the power state change
 <p>
#### RELATED LINKS

* [Get-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServer) 
* [Get-HPOVServerProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServerProfile)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVServer "Encl1, Bay 1" | Set-HPOVServerPower | Wait-HPOVTaskComplete

</pre>
Power on the specific server device by passing the Server Object via pipeline to Set-HPOVServerPower.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVServer "Encl1, Bay 1" | Set-HPOVServerPower -powerState off -powerControl PressAndHold

</pre>
Power off the specific server device by passing the Server Object via pipeline to Set-HPOVServerPower.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $task = Get-HPOVServerProfile "Profile1" -ApplianceConnection "MyAppliance.domain.com" | Set-HPOVServerPower -powerState On -powerControl MomentaryPress

</pre>
Power on the specific server hardware by using the Server Profile object.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Set-HPOVServerPower

#### SYNOPSIS

Set the power state of a server.

#### SYNTAX

<pre><code> Set-HPOVServerPower [-server] &lt;Object&gt; [[-powerState] &lt;String&gt;] [[-powerControl] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Set the power state of the server using the virtual power button.

#### PARAMETERS


`-server <Object>`

	Aliases [-name, -uri, -serverUri] 

 The server object, URI or Name, or can be a Server Profile object. 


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


`-powerState [<String>]`

	Optional power state.  Default is On, other option is Off 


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
<td>On </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-powerControl [<String>]`

	Optional setting to control the virtual power button.  Default is MomentaryPress, other options are PressAndHold, ColdBoot and Reset 

  
 Current state powerState powerControl   Result 
 ------------- ---------- ------------   ------ 
 OnOn MomentaryPress Exception: cannot achieve desired power state via the specified power control 
 OnOn PressAndHold   Exception: cannot achieve desired power state via the specified power control 
 OnOn ColdBoot   OK 
 OnOn Reset  OK 
 OnOffMomentaryPress OK (just have to assume that there’s an OS on the server and it will power off the server someday…) 
 OnOffPressAndHold   OK 
 OnOffColdBoot   Exception: cannot achieve desired power state via the specified power control 
 OnOffReset  Exception: cannot achieve desired power state via the specified power control 
 Off   On MomentaryPress OK 
 Off   On PressAndHold   Exception: cannot achieve desired power state via the specified power control 
 Off   On ColdBoot   Exception: cannot achieve desired power state via the specified power control 
 Off   On Reset  Exception: cannot achieve desired power state via the specified power control 
 Off   OffMomentaryPress Exception: cannot achieve desired power state via the specified power control 
 Off   OffPressAndHold   Exception: cannot achieve desired power state via the specified power control 
 Off   OffColdBoot   Exception: cannot achieve desired power state via the specified power control 
 Off   OffReset  Exception: cannot achieve desired power state via the specified power control 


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
<td>MomentaryPress </td></tr>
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
 <p> Server Hardware Name
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Server Hardware Resource
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async task that tracks the power state change
 <p>
#### RELATED LINKS

* [Get-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServer) 
* [Get-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVProfile)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVServer "Encl1, Bay 1" | Set-HPOVServerPower

</pre>
Power on the specific server device by passing the Server Object via pipeline to Set-HPOVServerPower.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVServer "Encl1, Bay 1" | Set-HPOVServerPower -powerState off -powerControl PressAndHold

</pre>
Power off the specific server device by passing the Server Object via pipeline to Set-HPOVServerPower.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $pro = Get-HPOVProfile "Profile1"
PS C:\> Set-HPOVServerPower -serverUri $pro.configuration.assignedToServerUri -powerState On -powerControl MomentaryPress


</pre>
Power on the specific server hardware by using the Server Profiles assignedToServerUri property.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Set-HPOVServerPower

#### SYNOPSIS

Set the power state of a server.

#### SYNTAX

<pre><code> Set-HPOVServerPower [-server] &lt;Object&gt; [[-powerState] &lt;String&gt;] [[-powerControl] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Set the power state of the server using the virtual power button.

#### PARAMETERS


`-server <Object>`

	Aliases [-name, -uri, -serverUri] 

 The server object, URI or Name, or can be a Server Profile object. 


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


`-powerState [<String>]`

	Optional power state.  Default is On, other option is Off 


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
<td>On </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-powerControl [<String>]`

	Optional setting to control the virtual power button.  Default is MomentaryPress, other options are PressAndHold, ColdBoot and Reset 

  
 Current state powerState powerControl   Result 
 ------------- ---------- ------------   ------ 
 OnOn MomentaryPress Exception: cannot achieve desired power state via the specified power control 
 OnOn PressAndHold   Exception: cannot achieve desired power state via the specified power control 
 OnOn ColdBoot   OK 
 OnOn Reset  OK 
 OnOffMomentaryPress OK (just have to assume that there’s an OS on the server and it will power off the server someday…) 
 OnOffPressAndHold   OK 
 OnOffColdBoot   Exception: cannot achieve desired power state via the specified power control 
 OnOffReset  Exception: cannot achieve desired power state via the specified power control 
 Off   On MomentaryPress OK 
 Off   On PressAndHold   Exception: cannot achieve desired power state via the specified power control 
 Off   On ColdBoot   Exception: cannot achieve desired power state via the specified power control 
 Off   On Reset  Exception: cannot achieve desired power state via the specified power control 
 Off   OffMomentaryPress Exception: cannot achieve desired power state via the specified power control 
 Off   OffPressAndHold   Exception: cannot achieve desired power state via the specified power control 
 Off   OffColdBoot   Exception: cannot achieve desired power state via the specified power control 
 Off   OffReset  Exception: cannot achieve desired power state via the specified power control 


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
<td>MomentaryPress </td></tr>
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
 <p> Server Hardware Name
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Server Hardware Resource
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Async task that tracks the power state change
 <p>
#### RELATED LINKS

* [Get-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServer) 
* [Get-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVProfile)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVServer "Encl1, Bay 1" | Set-HPOVServerPower

</pre>
Power on the specific server device by passing the Server Object via pipeline to Set-HPOVServerPower.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVServer "Encl1, Bay 1" | Set-HPOVServerPower -powerState off -powerControl PressAndHold

</pre>
Power off the specific server device by passing the Server Object via pipeline to Set-HPOVServerPower.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $pro = Get-HPOVProfile "Profile1"
PS C:\> Set-HPOVServerPower -serverUri $pro.configuration.assignedToServerUri -powerState On -powerControl MomentaryPress


</pre>
Power on the specific server hardware by using the Server Profiles assignedToServerUri property.

            
            

***
<div align=right><a href="#Top">Top</a></div>


